# DevOps Handoff: SGA Pipeline Deployment

Complete task list to deploy the SGA ML pipeline into the GiveCampus AWS
accounts. Terraform is already applied by Olivier. This covers container
deployment, wiring to client data, and production cutover.

---

## Account Layout

GiveCampus has three AWS accounts involved:

| Account | Purpose | What Lives There |
|---------|---------|-----------------|
| **Data Platform** | Existing data | Parquet files, pickle models (written by current Heroku nightly job) |
| **ML Platform** | SageMaker | ECR repo, SageMaker pipelines, Processing Jobs, Training Jobs, Lambda, Secrets Manager, CloudWatch |
| **Production** (new) | App-facing output | Output S3 bucket for ask_amounts.json (Olivier is creating this) |

The SageMaker execution role in the ML account needs:
- **Read** access to the Data Platform bucket (parquets + models)
- **Write** access to the Production bucket (ask_amounts.json output)

---

## IAM Roles (created by Terraform)

Four roles exist in the ML account. Get the ARNs from Olivier (Terraform outputs):

| Role | Name Pattern | Purpose | Trust |
|------|-------------|---------|-------|
| SageMaker Execution | `sga-sagemaker-execution-{env}` | Runs Processing/Training Jobs | `sagemaker.amazonaws.com` |
| EventBridge Invoke | `sga-eventbridge-invoke-{env}` | Triggers pipeline on schedule | `events.amazonaws.com` |
| Lambda Webhook | `sga-lambda-webhook-{env}` | Sends HMAC webhook to Rails | `lambda.amazonaws.com` |
| Consultant Access | `sga-consultant-access-{env}` | A2C read-only (TEMPORARY -- remove after handoff) | A2C account with ExternalId |

### SageMaker Execution Role Permissions

This role has least-privilege policies for:
- **S3**: ListBucket + GetObject on `smart_segments/*` and `smart_ask_amounts/*/request.json`; PutObject on `smart_ask_amounts/*`
- **ECR**: Pull images from `sagemaker-sga` repo
- **Secrets Manager**: GetSecretValue on the webhook secret
- **CloudWatch**: CreateLogGroup/Stream, PutLogEvents, PutMetricData (namespaces: `SGA/Pipeline`, `SGA/ModelQuality`)
- **SageMaker**: CreateProcessingJob, CreateTrainingJob, Model Registry CRUD
- **IAM**: PassRole (to itself, for SageMaker service)

### Cross-Account S3 Access

The SageMaker execution role in the ML account needs a bucket policy on the
Data Platform bucket granting it read access. The Terraform IAM module
references `var.data_s3_bucket_arn` for this.

**If the bucket policy is NOT already set**, Olivier needs to add this to
the Data Platform bucket policy:

```json
{
  "Sid": "AllowSageMakerRead",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<ML_ACCOUNT_ID>:role/sga-sagemaker-execution-<env>"
  },
  "Action": ["s3:GetObject", "s3:ListBucket"],
  "Resource": [
    "arn:aws:s3:::<DATA_BUCKET>",
    "arn:aws:s3:::<DATA_BUCKET>/smart_segments/*",
    "arn:aws:s3:::<DATA_BUCKET>/smart_ask_amounts/*"
  ]
}
```

Similarly, the new Production bucket needs a policy allowing the SageMaker
execution role to write:

```json
{
  "Sid": "AllowSageMakerWrite",
  "Effect": "Allow",
  "Principal": {
    "AWS": "arn:aws:iam::<ML_ACCOUNT_ID>:role/sga-sagemaker-execution-<env>"
  },
  "Action": ["s3:PutObject"],
  "Resource": [
    "arn:aws:s3:::<OUTPUT_BUCKET>/smart_ask_amounts/*"
  ]
}
```

---

## Current State of Data

The client's existing nightly job (Heroku-side) writes flat parquet files
to S3 with ALL schools in each file. NOT partitioned by school. The Glue
ETL jobs we built are ready but haven't run yet (waiting on DB credentials).

For initial deployment, inference reads the existing flat parquets:

```
s3://<DATA_BUCKET>/smart_segments/system/datasets/
  school_metadata.parquet
  gifts.parquet
  affiliations.parquet
  birth_dates_and_class_years.parquet
  wealth.parquet
  contributions.parquet
  ask_amounts.parquet
```

Models (already in S3 from client's existing process):

```
s3://<DATA_BUCKET>/smart_segments/system/models/ask_amounts/
  MODEL_never_donors_ask_amounts.pkl     (~29.5 MB)
  MODEL_annual_fund_donors_ask_amounts.pkl (~213.8 MB)
  MODEL_leadership_donors_ask_amounts.pkl  (~16.3 MB)
```

Output goes to:

```
s3://<OUTPUT_BUCKET>/smart_ask_amounts/schools/{school}/segments/{segment}/ask_amounts.json
```

---

## SOW Deliverable Status

| SOW Deliverable | Status | What's Left |
|----------------|--------|-------------|
| A. SageMaker Processing Jobs (data extraction) | Code complete | Deploy container, wire to client data |
| B. SageMaker Training Jobs | Code complete | Deploy container, first real run needs data |
| C. Inference (ProcessingStep, not BatchTransform per kickoff) | Code complete | Deploy, smoke test |
| D. Orchestration (SageMaker Pipelines) | Code complete | Upsert pipeline defs to ML account |
| E. Monitoring and Alerting | Code complete | Verify CloudWatch in ML account |
| F. Infrastructure as Code | Applied by Olivier | Output bucket name pending |
| G. Documentation and Knowledge Transfer | RUNBOOK, ROLLBACK, ARCHITECTURE done | KT session TBD |

---

## Task 1: Configure GitHub Actions for ML Account

Set in repo GitHub Actions secrets:

| Secret | Value | Get From |
|--------|-------|----------|
| `AWS_ROLE_ARN` | OIDC role ARN for GitHub Actions to push to ECR | Olivier |

The workflow (`.github/workflows/deploy.yml`) uses OIDC federation -- no
access keys stored. On push to main: runs tests, builds Docker image,
pushes to ECR with commit SHA tag + `latest`.

**Verify**: push a commit to main, confirm workflow passes and image appears in ECR.

---

## Task 2: Build and Push Docker Image

GitHub Actions does this automatically. For manual first push:

```bash
# Auth to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  <ML_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com

# Build
docker build -t sagemaker-sga:latest .

# Tag + push
docker tag sagemaker-sga:latest \
  <ML_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/sagemaker-sga:latest
docker push \
  <ML_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/sagemaker-sga:latest
```

**Verify**: image visible in ECR console with `latest` tag.

---

## Task 3: Verify Cross-Account S3 Read (Data Platform -> ML)

The SageMaker execution role needs to read parquets and models from the
Data Platform bucket. Test with the execution role:

```bash
# From a machine with ML account creds, assume the SageMaker role
aws sts assume-role \
  --role-arn arn:aws:iam::<ML_ACCOUNT_ID>:role/sga-sagemaker-execution-<env> \
  --role-session-name test-s3

# With the assumed creds, try reading
aws s3 ls s3://<DATA_BUCKET>/smart_segments/system/datasets/
aws s3 ls s3://<DATA_BUCKET>/smart_segments/system/models/ask_amounts/
aws s3 cp s3://<DATA_BUCKET>/smart_segments/system/datasets/school_metadata.parquet /tmp/test.parquet
```

**If AccessDenied**: Olivier needs to add the bucket policy shown in the
Cross-Account S3 Access section above.

---

## Task 4: Verify Cross-Account S3 Write (ML -> Production)

Same pattern, test write to the output bucket:

```bash
# With assumed SageMaker role creds
echo '{"test": true}' > /tmp/test.json
aws s3 cp /tmp/test.json s3://<OUTPUT_BUCKET>/smart_ask_amounts/test/test.json
aws s3 rm s3://<OUTPUT_BUCKET>/smart_ask_amounts/test/test.json
```

**If AccessDenied**: Olivier needs the write bucket policy shown above.

**BLOCKED ON**: Output bucket name from Olivier.

---

## Task 5: Verify Secrets Manager

The Lambda webhook needs two values from Secrets Manager in the ML account:

```bash
# Check secrets exist
aws secretsmanager describe-secret \
  --secret-id sga/webhook-hmac-key/<env> --region us-east-1

aws secretsmanager describe-secret \
  --secret-id sga/app-config/<env> --region us-east-1
```

The webhook secret must contain:
- `SMART_ASK_AMOUNTS_WEBHOOK_SECRET` -- HMAC signing key (from Michael's team)
- `SMART_ASK_AMOUNTS_WEBHOOK_ENDPOINT` -- Rails webhook URL (from Michael's team)

**BLOCKED ON**: Webhook endpoint URL and HMAC key from Michael.

---

## Task 6: Collect Configuration Values

Get these from Olivier before proceeding to Task 7:

| Config | Example | Source |
|--------|---------|--------|
| ML Account ID | `123456789012` | Olivier |
| ECR image URI | `123456789012.dkr.ecr.us-east-1.amazonaws.com/sagemaker-sga:latest` | Task 2 output |
| SageMaker execution role ARN | `arn:aws:iam::123456789012:role/sga-sagemaker-execution-prod` | Terraform output: `sagemaker_execution_role_arn` |
| Lambda webhook ARN | `arn:aws:lambda:us-east-1:123456789012:function:sga-webhook` | Terraform output or Lambda console |
| Data S3 bucket | `give-campus-modeling-api-prod` (or whatever the existing bucket is) | Olivier |
| Output S3 bucket | **PENDING** | Olivier creating in production account |
| Webhook secret name | `sga/webhook-hmac-key/prod` | Terraform secrets module |
| Region | `us-east-1` | Confirm with Olivier |

**NOTE on split buckets**: If the data bucket (read) and output bucket (write)
are in different accounts, the inference entrypoint currently uses a single
`S3_BUCKET` env var. We need a small code change to support separate
`S3_DATA_BUCKET` and `S3_OUTPUT_BUCKET`. Flag this -- Ross can do it in
10 minutes if needed.

---

## Task 7: Upsert SageMaker Pipelines

Register the pipeline definitions in the ML account. Run from a SageMaker
notebook, local machine with ML account creds, or add as a CI step:

```python
import boto3
import sagemaker
from pipelines.inference_pipeline import create_inference_pipeline
from pipelines.training_pipeline import create_training_pipeline

# Fill in from Task 6
IMAGE_URI = "<ML_ACCOUNT_ID>.dkr.ecr.us-east-1.amazonaws.com/sagemaker-sga:latest"
ROLE_ARN  = "arn:aws:iam::<ML_ACCOUNT_ID>:role/sga-sagemaker-execution-<env>"
LAMBDA_ARN = "arn:aws:lambda:us-east-1:<ML_ACCOUNT_ID>:function:sga-webhook"
S3_BUCKET = "<OUTPUT_BUCKET>"

session = sagemaker.Session(boto_session=boto3.Session(region_name="us-east-1"))

# Inference pipeline
inference = create_inference_pipeline(
    pipeline_image_uri=IMAGE_URI,
    pipeline_role_arn=ROLE_ARN,
    lambda_arn=LAMBDA_ARN,
    pipeline_s3_bucket=S3_BUCKET,
    sagemaker_session=session,
)
inference.upsert(role_arn=ROLE_ARN)
print("Inference pipeline upserted")

# Training pipeline
training = create_training_pipeline(
    pipeline_image_uri=IMAGE_URI,
    pipeline_role_arn=ROLE_ARN,
    pipeline_s3_bucket=S3_BUCKET,
    sagemaker_session=session,
)
training.upsert(role_arn=ROLE_ARN)
print("Training pipeline upserted")
```

**Verify**: both pipelines visible in SageMaker console -> Pipelines.

---

## Task 8: Smoke Test (TestRun=true)

```bash
aws sagemaker start-pipeline-execution \
  --pipeline-name sga-inference-pipeline \
  --pipeline-parameters '[
    {"Name": "SchoolName", "Value": "GeorgeWashingtonUniversity"},
    {"Name": "SegmentId", "Value": "never_donors"},
    {"Name": "Strategy", "Value": "neutral"},
    {"Name": "NumAsks", "Value": "3"},
    {"Name": "TestRun", "Value": "true"}
  ]' \
  --region us-east-1
```

**Verify**:
- [ ] Processing Job starts and completes (SageMaker console -> Processing Jobs)
- [ ] CloudWatch logs clean (`/aws/sagemaker/ProcessingJobs`, filter for job name)
- [ ] Output JSON written to S3 test path
- [ ] CloudWatch metrics in `SGA/Pipeline` namespace
- [ ] NO webhook fired (TestRun=true)

**If it fails**, check in this order:
1. ECR image pull -- does the role have ecr:GetDownloadUrlForLayer?
2. S3 data read -- can the role read the parquets? (Task 3)
3. S3 model read -- can the role read the pkl files? (Task 3)
4. Parquet paths -- do they match `src/shared/constants.py` S3_DATA_PREFIX?
5. Model paths -- do they match `src/shared/constants.py` S3_LEGACY_MODEL_PATH_TEMPLATE?
6. CloudWatch logs -- look at the actual error message

---

## Task 9: Webhook Test (TestRun=false)

**BLOCKED ON**: Output bucket, webhook endpoint URL, HMAC key in Secrets Manager.

```bash
aws sagemaker start-pipeline-execution \
  --pipeline-name sga-inference-pipeline \
  --pipeline-parameters '[
    {"Name": "SchoolName", "Value": "GeorgeWashingtonUniversity"},
    {"Name": "SegmentId", "Value": "never_donors"},
    {"Name": "Strategy", "Value": "neutral"},
    {"Name": "NumAsks", "Value": "3"},
    {"Name": "TestRun", "Value": "false"}
  ]' \
  --region us-east-1
```

**Verify**:
- [ ] Output at `s3://<OUTPUT_BUCKET>/smart_ask_amounts/schools/GeorgeWashingtonUniversity/segments/never_donors/ask_amounts.json`
- [ ] Lambda invoked (check `/aws/lambda/sga-webhook` CloudWatch logs)
- [ ] Rails received the HMAC-signed POST (confirm with Michael's team)
- [ ] HMAC signature validated on Rails side

---

## Task 10: Run All Three Segments

Once single-segment works, run all three:

```bash
for SEGMENT in never_donors annual_fund_donors leadership_donors; do
  aws sagemaker start-pipeline-execution \
    --pipeline-name sga-inference-pipeline \
    --pipeline-parameters "[
      {\"Name\": \"SchoolName\", \"Value\": \"GeorgeWashingtonUniversity\"},
      {\"Name\": \"SegmentId\", \"Value\": \"$SEGMENT\"},
      {\"Name\": \"Strategy\", \"Value\": \"neutral\"},
      {\"Name\": \"NumAsks\", \"Value\": \"3\"},
      {\"Name\": \"TestRun\", \"Value\": \"false\"}
    ]" \
    --region us-east-1
  echo "Started $SEGMENT"
done
```

**Verify**: all three complete, three output files in S3, three webhooks received.

---

## Task 11: Enable EventBridge Schedules (Cutover)

**DO NOT START without explicit go-ahead from Michael and Ross.**

Olivier applies:

```bash
terraform apply \
  -var="enable_schedules=true" \
  -var-file=environments/prod.tfvars
```

This enables nightly EventBridge rules for all 3 segments.

**Emergency rollback** (< 5 minutes):
```bash
terraform apply \
  -var="enable_schedules=false" \
  -var-file=environments/prod.tfvars -auto-approve
```

See ROLLBACK.md for full procedure.

---

## Task 12: Parallel Run Validation

Run SageMaker alongside Heroku for the agreed validation period (suggest 2 weeks):

- SageMaker runs with `TestRun=true` (writes to test prefix, no webhook)
- Heroku remains production
- Compare outputs daily
- When outputs match consistently, proceed to cutover (Task 11)

---

## Pending Decisions (blockers)

| What | Who | Status |
|------|-----|--------|
| Output S3 bucket name (production account) | Olivier | Creating -- needs name from Michael |
| Webhook endpoint URL | Michael | Must go into Secrets Manager |
| HMAC signing key | Michael | Must go into Secrets Manager |
| EventBridge cron schedule times | Michael | What time per segment? |
| Parallel run duration | Michael | 2 weeks suggested |
| Split data vs output bucket code change? | Ross | 10 min if needed, flag it |
| Glue DB credentials (RDS + Snowflake) | Olivier | Not blocking inference, needed for Glue ETL later |

---

## Out of Scope (follow-on engagement)

These were discussed with Michael but are NOT part of this deployment:

- Removing request.json dependency
- Snowflake-driven school discovery (batch all schools nightly)
- All strategies in one run
- Per-school error isolation in batch mode
- Data partitioning (splitting flat parquets by school)

Architecture supports all of it. Orchestration-layer refactoring, not a rebuild.

---

## File Reference

| What | Where |
|------|-------|
| Dockerfile | `Dockerfile` |
| CI/CD | `.github/workflows/deploy.yml` |
| Inference pipeline | `pipelines/inference_pipeline.py` |
| Training pipeline | `pipelines/training_pipeline.py` |
| Pipeline parameters | `pipelines/shared/parameters.py` |
| Step defaults (instance type, volume, timeout) | `pipelines/shared/steps.py` |
| Inference entrypoint | `src/inference/entrypoint.py` |
| Training entrypoint | `src/training/entrypoint.py` |
| Webhook Lambda | `lambda/webhook/handler.py` |
| Glue ETL entrypoint | `src/data_processing/glue_entrypoint.py` |
| S3 path constants | `src/shared/constants.py` |
| Rollback procedure | `ROLLBACK.md` |
| Operational runbook | `RUNBOOK.md` |
| Architecture | `ARCHITECTURE.md` |
