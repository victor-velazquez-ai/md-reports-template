# Architecture: SGA ML Pipeline (SageMaker)

Detailed component descriptions for the GiveCampus Smart Gift Arrays pipeline migrated from Heroku to AWS SageMaker.

## System Overview

The pipeline generates Suggested Gift Arrays (SGAs) for fundraising constituents using R2-weighted VotingRegressor ensemble models across three donor segments. It runs as SageMaker Processing Jobs triggered by EventBridge on a per-segment schedule.

```mermaid
flowchart TD
    EB[EventBridge Rules] --> IP[Inference Pipeline]
    GH[GitHub Actions] --> TP[Training Pipeline]
    IP --> S3D[(S3: Parquet Data)]
    IP --> S3M[(S3: Pickle Models)]
    IP --> S3O[(S3: JSON Output)]
    IP --> CW[CloudWatch]
    IP --> Rails[Rails App]
    TP --> S3D
    TP --> S3M
    TP --> MR[Model Registry]
    CW --> SNS[SNS Alerts]
    Glue[Glue ETL] --> PG[(Postgres RDS)]
    Glue --> SF[(Snowflake)]
    Glue --> S3D
```

## Component Details

### 1. Data Extraction Layer (`src/data_processing/`)

Extracts raw data from two database sources:

- **Postgres RDS ("follower")**: Constituents, user_id mappings, email mappings, people table
- **Snowflake ("warehouse")**: School metadata, gift history, aggregated stats

Outputs 7 Parquet datasets per school to S3:
1. `school_metadata.parquet`: school-level attributes (state, size, type)
2. `gifts.parquet`: gift history (ml_id, created_at, paid_amount, source, type)
3. `affiliations.parquet`: affiliation flags (alum, parent, friend, student, etc.)
4. `birth_dates_and_class_years.parquet`: age and graduation data
5. `wealth.parquet`: net worth estimates
6. `contributions.parquet`: contribution history (converted/unconverted)
7. `ask_amounts.parquet`: previous ask amounts

SQL queries are centralized in `src/data_processing/extraction.py`.

### 2. Data Preprocessing Layer (`src/data_processing/transformation.py`)

Applies transformations from `data_preprocessing.py`:

- **clean_identifiers**: Lowercase, strip non-alphanumeric, remove leading zeros
- **define_ml_id**: Composite key `EXTERNAL-{external_id_cleaned}-SCHOOL-{category_id}`
- **build_gifts_dataset**: Deduplication (same amount within 1 day from different source), recurring gift detection (25-35 day intervals with identical amounts)
- **process_dataset**: Per-source mapping and feature engineering prep

### 3. Inference Layer (`src/inference/`)

The core batch inference pipeline, running as a SageMaker Processing Job.

**Entrypoint** (`entrypoint.py`):
1. Parse and validate environment variables
2. Load request.json from S3 (constituent_ids, school_id, strategy, num_asks)
3. Load 7 Parquet datasets for the school
4. Load segment-specific pickle model (only the requested segment is loaded, not all three)
5. Run feature engineering
6. Route constituents to segment models by max_gift_size
7. Predict with VotingRegressor + compute confidence scores
8. Post-process: strategy multipliers, lapse decay, wealth adjustment, SGA spacing
9. Write output to SageMaker channel and backward-compatible S3 path
10. Emit CloudWatch metrics
11. Send HMAC-SHA256 webhook (if test_run == false)

**Config** (`config.py`):
- 3 segment configs with train_cols, prediction_criteria, model paths
- 3 strategy configs (conservative/neutral/aggressive) with multipliers and decay parameters
- 7 dataset configs with leak prevention settings

**Feature Engineering** (`feature_engineering.py`):
- Shared between inference and training (same code path)
- Builds features from 7 datasets: count features, stat features, days-since features, years-since features, last-value features, consecutive-year streaks
- Data leak prevention: filters gifts/contributions by time window
- Dynamic time windows using constituent-specific fw_end dates

**Prediction** (`prediction.py`):
- `predict(model, X)`: VotingRegressor.predict()
- `confidence_score(model, X)`: 1 - (std of estimator predictions / mean)

**Post-Processing** (`post_processing.py`):
- Lapse decay: strategy-specific exponential decay based on days_since_last_gift
- Wealth adjustment: net_worth / wealth_factor added to lower bound
- Strategy multiplier: 1.0 (conservative), 1.05 (neutral), 1.1 (aggressive)
- Rounding to anchor amounts: 50, 100, 250, 500, 750, 1000, 1500, 2500, 5000, 10000, 25000, 50000
- SGA spacing: evenly spaced between rounded lower and upper bounds
- Non-decreasing constraint enforced

**Output** (`output.py`):
- JSON array with ml_id, external_id, ask_amounts (sga_1 through sga_n)
- Dual write: `/opt/ml/processing/output/ask_amounts.json` and S3 backward-compatible path
- Metadata JSON with school_id for Lambda consumption

**Webhook** (`webhook.py`):
- HMAC-SHA256 signed payload POST to Rails endpoint
- Retry up to 3 times with exponential backoff on 5xx errors
- Skipped when test_run == true

### 4. Training Layer (`src/training/`)

Model retraining with hyperparameter optimization.

**Trainer** (`trainer.py`):
- 4 estimators, each wrapped in Pipeline(StandardScaler + estimator):
  - RandomForestRegressor
  - XGBRegressor (xgboost, not sklearn GradientBoosting)
  - KNeighborsRegressor
  - MLPRegressor
- GridSearchCV with cv=4 cross-validation per estimator
- R2-weighted ensemble: `weight_i = max(r2_score(y_test, pred_i), 0)`, normalized
- Retrain ensemble on full data (train + test combined) for production
- Training samples capped at 1M rows with stratified school_id split

**Entrypoint** (`entrypoint.py`):
- Parse SEGMENT_ID, S3_BUCKET, SECRET_NAME
- Load training datasets, run feature engineering (shared module)
- Segment-specific filtering and feature selection
- Train, evaluate, save model to S3
- Emit training metrics to CloudWatch

### 5. Orchestration Layer (`pipelines/`)

SageMaker Pipeline definitions using the SageMaker SDK.

**Inference Pipeline** (`inference_pipeline.py`):
- Parameters: SchoolName, SegmentId, Strategy (default "neutral"), NumAsks (default 3), TestRun (default false)
- ProcessingStep: ScriptProcessor with ECR image, ml.m5.2xlarge, 30GB volume, 1-hour timeout
- ProcessingOutput: inference_output channel from `/opt/ml/processing/output`
- Retry policy: 3 retries on SageMaker internal failures
- LambdaStep: Conditional on TestRun == false, invokes webhook Lambda

**Training Pipeline** (`training_pipeline.py`):
- Parameters: Segment
- TrainingStep: Estimator with ECR image, ml.m5.2xlarge
- ConditionStep: R2 >= threshold gates model registration
- ModelStep: Register in Model Registry with PendingManualApproval

**Shared** (`shared/parameters.py`, `shared/steps.py`):
- Common parameter definitions and step builder utilities

### 6. Lambda Webhook (`lambda/webhook/handler.py`)

Lightweight Lambda function for webhook delivery:
- Fetches HMAC key from Secrets Manager
- Signs payload with HMAC-SHA256
- POSTs to Rails webhook endpoint
- Retries on 5xx errors
- Logs all steps to CloudWatch

### 7. Infrastructure (Terraform)

All infrastructure defined as code and managed separately. Modules:

| Module | Purpose |
|--------|---------|
| `ecr/` | ECR repository with image scanning and lifecycle policy |
| `iam/` | 6 IAM roles: SageMaker execution, EventBridge invoke (SageMaker), EventBridge invoke (Glue), Lambda webhook, Glue execution, consultant access |
| `s3/` | Cross-account bucket policies (ML account -> data account) |
| `secrets/` | Secrets Manager for HMAC key, app config, RDS credentials, Snowflake credentials |
| `sagemaker/` | Pipeline definitions, Model Package Groups |
| `eventbridge/` | 3 rules (one per segment), `enable_schedules` variable for safe cutover |
| `glue/` | 2 Glue ETL jobs (full + delta), JDBC/Snowflake connections, script bucket, EventBridge schedules (`enable_glue_schedules` toggle) |
| `monitoring/` | CloudWatch alarms, dashboard, SNS topic, Model Monitor |

Remote state: S3 + DynamoDB backend. Environment-specific tfvars for dev/staging/prod.

### 8. CI/CD (`.github/workflows/`)

**deploy.yml** (push to main):
1. test: pytest + ruff + mypy
2. build: Docker -> ECR with commit SHA tag

**pr-check.yml** (pull requests):
1. test: pytest + ruff + mypy

### 9. Observability

**CloudWatch Metrics**:
- Namespace `SGA/Pipeline`: InferenceDuration, RecordCount, JobSuccess, JobFailure
- Namespace `SGA/ModelQuality`: PredictionMean, PredictionMedian, PredictionStdDev, PredictionMin, PredictionMax, ConfidenceMean
- Namespace `SGA/Training`: TrainingDuration, TrainingSampleCount, R2Score
- Dimensions: SchoolName, SegmentId, Segment

**CloudWatch Alarms**:
- Pipeline failure (JobFailure > 0)
- Duration exceeded (InferenceDuration > 1800s)
- Zero records (RecordCount == 0)
- Webhook failure

**CloudWatch Dashboard**: Execution timeline, prediction distributions, error rates, confidence trends.

**Model Monitor**: Data drift and prediction drift detection, daily schedule, alerts via SNS.

**SNS**: Email alerts for all alarm states.

### 10. Error Handling

| Error | Handler | Outcome |
|-------|---------|---------|
| S3 request.json not found | FileNotFoundError | Job fails, CloudWatch alarm |
| Model pickle deserialization | RuntimeError (logs scikit-learn version) | Job fails, CloudWatch alarm |
| Dataset Parquet read failure | IOError with 3 retries | Job fails, CloudWatch alarm |
| Empty constituent_ids | Log warning, empty output, skip webhook | Success (RecordCount=0) |
| Webhook delivery failure | Lambda retry 3x, log error, emit metric | Partial success |
| Parameter validation failure | ValueError before S3 access | Job fails, CloudWatch alarm |
| Out of memory | OOM signal from SageMaker | Job fails, CloudWatch alarm |
| Secrets Manager access denied | PermissionError | Job fails, CloudWatch alarm |

S3 operations use adaptive retry: `botocore.config.Config(retries={"max_attempts": 3, "mode": "adaptive"})`.
