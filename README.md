# SGA ML Pipeline: SageMaker Migration

Migration of the GiveCampus Smart Gift Arrays (SGA) scikit-learn pipeline from Heroku to AWS SageMaker. The pipeline generates Suggested Gift Arrays for fundraising constituents using R2-weighted VotingRegressor ensemble models (RandomForest, XGBoost, KNN, MLP) across three donor segments.

## Why This Migration

The original pipeline ran on Heroku with a custom S3 client and environment-variable-based secrets. This migration moves to AWS-native services (SageMaker Processing Jobs for compute, EventBridge for scheduling, Secrets Manager for credentials, and CloudWatch for observability) while preserving the exact ML logic and numerical output.

## Architecture

```mermaid
graph LR
    EB[EventBridge Rules<br/>3 per segment] -->|trigger| SP[SageMaker Pipeline]
    SP --> PJ[Processing Job<br/>ml.m5.2xlarge]
    PJ -->|read models| S3M[(S3<br/>models/*.pkl)]
    PJ -->|read data| S3D[(S3<br/>data/*.parquet)]
    PJ -->|write output| S3O[(S3<br/>ask_amounts.json)]
    PJ -->|emit metrics| CW[CloudWatch<br/>SGA/Pipeline<br/>SGA/ModelQuality]
    SP -->|conditional| LF[Lambda<br/>Webhook]
    LF -->|HMAC-SHA256 POST| Rails[Rails App]
    CW --> Alarms[CloudWatch Alarms]
    Alarms --> SNS[SNS Email Alerts]
```

### Data Flow: Inference

```mermaid
sequenceDiagram
    participant EB as EventBridge
    participant SM as SageMaker Pipeline
    participant S3 as S3 Bucket
    participant CW as CloudWatch
    participant LM as Lambda Webhook
    participant Rails as Rails App

    EB->>SM: Trigger (school, segment, strategy)
    SM->>S3: Load request.json
    SM->>S3: Load 7 Parquet datasets
    SM->>S3: Load segment pickle model
    Note over SM: Feature engineering
    Note over SM: VotingRegressor.predict()
    Note over SM: Post-processing (decay, rounding, SGA spacing)
    SM->>S3: Write ask_amounts.json
    SM->>CW: Emit metrics (duration, record count, prediction stats)
    alt test_run == false
        SM->>LM: Invoke webhook Lambda
        LM->>Rails: HMAC-SHA256 signed POST
    end
```

### Data Flow: Training

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant SM as SageMaker Training Pipeline
    participant S3 as S3 Bucket
    participant MR as Model Registry

    GH->>SM: Trigger training (segment)
    SM->>S3: Load training datasets (7 Parquet files)
    Note over SM: Feature engineering (shared module)
    Note over SM: GridSearchCV (cv=4) for 4 estimators
    Note over SM: Compute R2-weighted ensemble
    Note over SM: Retrain on full data
    SM->>S3: Save pickle model
    Note over SM: ConditionStep (R2 >= threshold?)
    alt R2 passes threshold
        SM->>MR: Register model (PendingManualApproval)
    end
```

## Donor Segments

| Segment | Criteria | Feature Columns | Model Size |
|---------|----------|----------------|------------|
| never_donors | max_gift_size == -1 | 15 | ~29.5 MB |
| annual_fund_donors | 0 < max_gift_size <= 5000 | 21 | ~213.8 MB |
| leadership_donors | 5000 < max_gift_size <= 50000 | 21 | ~16.3 MB |

## Prerequisites

- AWS account with SageMaker, S3, EventBridge, Lambda, CloudWatch, Secrets Manager access
- IAM roles configured (deployed via Terraform, managed separately)
- Python 3.10
- Docker (for building the Processing Job container image)
- GitHub repository access with Actions enabled

## Setup

```bash
# Clone the repository
git clone <repo-url>

# Install Python dependencies
pip install -r requirements.txt

# macOS only: install libomp for xgboost training tests
brew install libomp

# Run tests
pytest tests/ -q --tb=short -x

# Build Docker image locally
docker build -t sagemaker-sga:local .
```

## Project Structure

```
src/
  inference/           Batch inference pipeline code
    config.py          Segment, strategy, and dataset configuration
    data_loading.py    S3 Parquet + pickle loading
    entrypoint.py      Main Processing Job script
    feature_engineering.py  Feature builders (shared with training)
    output.py          JSON formatting + dual S3 write
    post_processing.py SGA generation (decay, rounding, spacing)
    prediction.py      VotingRegressor predict + confidence
    webhook.py         HMAC-SHA256 webhook sender
  training/            Model training pipeline code
    entrypoint.py      Main Training Job script
    trainer.py         GridSearchCV, ensemble building, model save
  shared/              Shared modules
    constants.py       DataFrame keys, segment names, S3 path templates
    identifiers.py     clean_identifiers, define_ml_id
    s3_client.py       boto3 S3 wrapper (replaces Heroku s3c)
    secrets.py         Secrets Manager wrapper (replaces app_context)
  data_processing/     Data extraction and transformation
    entrypoint.py      Processing Job entrypoint
    extraction.py      SQL query execution
    glue_entrypoint.py Glue job wrapper (injects DB functions via DI)
    scheduling.py      Delta vs full refresh logic
    transformation.py  Data cleaning and feature prep
pipelines/             SageMaker Pipeline definitions
  inference_pipeline.py   ProcessingStep -> LambdaStep
  training_pipeline.py    TrainingStep -> ConditionStep -> ModelStep
  shared/parameters.py    Pipeline parameter definitions
  shared/steps.py         Shared step builders
lambda/webhook/        Webhook Lambda function
  handler.py           HMAC-SHA256 signed POST to Rails
.github/workflows/     CI/CD pipelines
  deploy.yml           Test, build Docker image, push to ECR
  pr-check.yml         PR validation (pytest, ruff, mypy)
tests/                 Unit and property-based tests
```

## Environment Variables

The inference Processing Job reads these from its SageMaker environment:

| Variable | Description | Example |
|----------|-------------|---------|
| `SCHOOL_NAME` | School identifier | `example_university` |
| `SEGMENT_ID` | Donor segment | `never_donors` |
| `STRATEGY` | Prediction strategy | `neutral` |
| `NUM_ASKS` | Number of SGA values | `3` |
| `TEST_RUN` | Skip webhook if true | `false` |
| `S3_BUCKET` | S3 bucket name | `give-campus-modeling-api-prod` |
| `SECRET_NAME` | Secrets Manager secret | `sga/webhook/prod` |

## S3 Path Structure

```
s3://give-campus-modeling-api-prod/
  smart_segments/system/
    models/ask_amounts/
      MODEL_never_donors_ask_amounts.pkl
      MODEL_annual_fund_donors_ask_amounts.pkl
      MODEL_leadership_donors_ask_amounts.pkl
    data/{school_name}/
      school_metadata.parquet
      gifts.parquet
      affiliations.parquet
      birth_dates_and_class_years.parquet
      wealth.parquet
      contributions.parquet
      ask_amounts.parquet
  smart_ask_amounts/
    schools/{school_name}/segments/{segment_id}/
      request.json
      ask_amounts.json
    test_runs/schools/{school_name}/segments/{segment_id}/
      request.json
      ask_amounts.json
```

## Deployment

Deployment is automated via GitHub Actions (`.github/workflows/deploy.yml`):

1. **test**: pytest, ruff lint, mypy type check
2. **build**: Docker build and push to ECR with commit SHA tag

For manual deployment:

```bash
# Build and push Docker image
docker build -t sagemaker-sga:$(git rev-parse --short HEAD) .
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com
docker tag sagemaker-sga:$(git rev-parse --short HEAD) <account-id>.dkr.ecr.us-east-1.amazonaws.com/sagemaker-sga:latest
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/sagemaker-sga:latest
```

## Rollback

Disable all EventBridge schedules in under 5 minutes (via Terraform, managed separately).

For model rollback: reject the current model version in SageMaker Model Registry. The previous approved version becomes active automatically.

See [ROLLBACK.md](ROLLBACK.md) for the full procedure.

## Operations

See [RUNBOOK.md](RUNBOOK.md) for operational procedures including:
- Manual inference triggers
- Log inspection
- Metrics and dashboards
- Error debugging
- Model retraining

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| scikit-learn | 1.5.2 | VotingRegressor ensemble, StandardScaler |
| xgboost | >=2.0.0 | XGBRegressor in training grids |
| numpy | 1.26.4 | Numerical operations |
| pandas | 2.1.4 | DataFrame processing |
| boto3 | 1.34.0 | AWS SDK (S3, Secrets Manager, CloudWatch) |
| requests | >=2.32.0 | Webhook HTTP POST |


