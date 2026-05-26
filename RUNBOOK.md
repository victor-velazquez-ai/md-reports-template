# Operational Runbook: SGA ML Pipeline

Day-to-day operational procedures for the SageMaker-based SGA pipeline.

## Table of Contents

1. [Trigger Manual Inference](#1-trigger-manual-inference)
2. [Check Logs](#2-check-logs)
3. [Inspect Metrics and Dashboard](#3-inspect-metrics-and-dashboard)
4. [Roll Back](#4-roll-back)
5. [Debug Common Errors](#5-debug-common-errors)
6. [Retrain Models](#6-retrain-models)
7. [Approve or Reject Models](#7-approve-or-reject-models)
8. [Contact List](#8-contact-list)

---

## 1. Trigger Manual Inference

### Via AWS CLI

```bash
# Start a pipeline execution for a specific school and segment
aws sagemaker start-pipeline-execution \
  --pipeline-name sga-inference-pipeline \
  --pipeline-parameters '[
    {"Name": "SchoolName", "Value": "example_university"},
    {"Name": "SegmentId", "Value": "never_donors"},
    {"Name": "Strategy", "Value": "neutral"},
    {"Name": "NumAsks", "Value": "3"},
    {"Name": "TestRun", "Value": "false"}
  ]' \
  --region us-east-1
```

### Via SageMaker Console

1. Open SageMaker Studio or the SageMaker console
2. Navigate to **Pipelines** -> **sga-inference-pipeline**
3. Click **Create execution**
4. Fill in parameters: SchoolName, SegmentId, Strategy, NumAsks, TestRun
5. Click **Start**

### Test Run (no webhook)

Set `TestRun` to `true` to write output to the `test_runs/` S3 prefix and skip the webhook to Rails:

```bash
aws sagemaker start-pipeline-execution \
  --pipeline-name sga-inference-pipeline \
  --pipeline-parameters '[
    {"Name": "SchoolName", "Value": "example_university"},
    {"Name": "SegmentId", "Value": "never_donors"},
    {"Name": "TestRun", "Value": "true"}
  ]' \
  --region us-east-1
```

### Check Execution Status

```bash
# List recent executions
aws sagemaker list-pipeline-executions \
  --pipeline-name sga-inference-pipeline \
  --sort-by CreationTime \
  --sort-order Descending \
  --max-results 5 \
  --region us-east-1

# Describe a specific execution
aws sagemaker describe-pipeline-execution \
  --pipeline-execution-arn <execution-arn> \
  --region us-east-1
```

---

## 2. Check Logs

### CloudWatch Log Groups

| Component | Log Group |
|-----------|-----------|
| Inference Processing Job | `/aws/sagemaker/ProcessingJobs` |
| Training Job | `/aws/sagemaker/TrainingJobs` |
| Lambda Webhook | `/aws/lambda/sga-webhook` |
| EventBridge | `/aws/events/sga-inference-*` |

### View Logs via CLI

```bash
# Tail inference job logs (most recent)
aws logs tail /aws/sagemaker/ProcessingJobs \
  --since 1h \
  --filter-pattern "sga-inference" \
  --region us-east-1

# Search for errors in the last 24 hours
aws logs filter-log-events \
  --log-group-name /aws/sagemaker/ProcessingJobs \
  --start-time $(date -d '24 hours ago' +%s000) \
  --filter-pattern "ERROR" \
  --region us-east-1
```

### View Logs via Console

1. Open CloudWatch -> **Log groups**
2. Select `/aws/sagemaker/ProcessingJobs`
3. Filter by log stream name containing the pipeline execution ID
4. Search for `ERROR`, `WARNING`, or specific school/segment names

---

## 3. Inspect Metrics and Dashboard

### CloudWatch Dashboard

Dashboard name: **SGA-Pipeline-Dashboard**

The dashboard shows:
- Inference execution duration trend
- Record count per execution
- Prediction distribution (mean, std, min, max)
- Job success/failure rate
- Confidence score distribution

### Key Metrics

| Metric | Namespace | What It Tells You |
|--------|-----------|-------------------|
| InferenceDuration | SGA/Pipeline | How long each inference run takes (seconds) |
| RecordCount | SGA/Pipeline | Number of constituents processed |
| JobSuccess | SGA/Pipeline | Count of successful executions |
| JobFailure | SGA/Pipeline | Count of failed executions |
| PredictionMean | SGA/ModelQuality | Average predicted ask amount |
| PredictionMedian | SGA/ModelQuality | Median predicted ask amount |
| PredictionStdDev | SGA/ModelQuality | Spread of predictions |
| ConfidenceMean | SGA/ModelQuality | Average model confidence |
| TrainingDuration | SGA/Training | How long each training run takes (seconds) |
| TrainingSampleCount | SGA/Training | Number of training samples used |
| R2Score | SGA/Training | R2 score of the trained ensemble model |

### Query Metrics via CLI

```bash
# Get inference duration for the last 24 hours
aws cloudwatch get-metric-statistics \
  --namespace SGA/Pipeline \
  --metric-name InferenceDuration \
  --dimensions Name=SegmentId,Value=never_donors \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 3600 \
  --statistics Average Maximum \
  --region us-east-1
```

### Alarms

| Alarm | Condition | Action |
|-------|-----------|--------|
| PipelineFailure | JobFailure > 0 in 5 min | SNS email alert |
| InferenceDurationExceeded | InferenceDuration > 1800s | SNS email alert |
| ZeroRecordCount | RecordCount == 0 | SNS email alert |
| WebhookFailure | Webhook errors > 0 | SNS email alert |

---

## 4. Roll Back

### Disable EventBridge Schedules (< 5 minutes)

```bash
# From the Terraform directory
terraform apply \
  -var="enable_schedules=false" \
  -var-file=environments/prod.tfvars
```

This disables all 3 EventBridge rules. No new pipeline executions will be triggered.

### Re-enable Heroku

1. Contact GiveCampus team to re-enable the Heroku scheduler
2. Verify Heroku pipeline produces correct output for a test school
3. Confirm webhook delivery to Rails

### Model Version Rollback

```bash
# List model versions for a segment
aws sagemaker list-model-packages \
  --model-package-group-name sga-never-donors \
  --sort-by CreationTime \
  --sort-order Descending \
  --region us-east-1

# Reject the current (bad) model version
aws sagemaker update-model-package \
  --model-package-arn <bad-version-arn> \
  --model-approval-status Rejected \
  --region us-east-1
```

The previous `Approved` version automatically becomes the active model for the next inference run.

See [ROLLBACK.md](ROLLBACK.md) for the full step-by-step procedure.

---

## 5. Debug Common Errors

### Model Load Failure

**Symptom**: `RuntimeError: Model deserialization failed` or `ModuleNotFoundError: No module named 'xgboost'`

**Diagnosis**:
1. Check the Docker image has the correct scikit-learn version (1.5.2)
2. Check the model pickle was trained with the same scikit-learn version
3. Check the ECR image tag matches the expected version

```bash
# Check which image the pipeline is using
aws sagemaker describe-pipeline \
  --pipeline-name sga-inference-pipeline \
  --region us-east-1
```

**Resolution**: Rebuild the Docker image with matching dependencies and push to ECR.

### S3 Access Denied

**Symptom**: `botocore.exceptions.ClientError: An error occurred (AccessDenied)`

**Diagnosis**:
1. Check the SageMaker execution role has the correct S3 permissions
2. Check the cross-account bucket policy allows the execution role
3. Verify the S3 bucket name and key prefix are correct

```bash
# Check the execution role's policies
aws iam list-attached-role-policies \
  --role-name sga-sagemaker-execution \
  --region us-east-1

# Test S3 access with the role
aws sts assume-role \
  --role-arn arn:aws:iam::<account-id>:role/sga-sagemaker-execution \
  --role-session-name test-access
```

**Resolution**: Update IAM policies in the Terraform IAM module and apply.

### Webhook Failure

**Symptom**: Webhook Lambda returns error, Rails does not receive data

**Diagnosis**:
1. Check Lambda logs: `/aws/lambda/sga-webhook`
2. Verify the HMAC key in Secrets Manager matches what Rails expects
3. Check the webhook URL is correct and Rails endpoint is reachable
4. Check for 4xx (auth issue) vs 5xx (Rails server issue) responses

```bash
# Check Lambda logs
aws logs tail /aws/lambda/sga-webhook \
  --since 1h \
  --region us-east-1

# Verify the secret exists
aws secretsmanager describe-secret \
  --secret-id sga/webhook/prod \
  --region us-east-1
```

**Resolution**: Update the HMAC key in Secrets Manager if it has rotated, or check Rails endpoint health.

### Out of Memory

**Symptom**: Processing Job killed with OOM signal

**Diagnosis**: The annual_fund_donors model is ~214MB. Combined with data loading, memory usage can spike.

**Resolution**: The Processing Job runs on ml.m5.2xlarge (32GB RAM). If OOM occurs:
1. Check if data volume has grown unexpectedly
2. Consider upgrading to ml.m5.4xlarge (64GB) in the pipeline definition
3. Check for memory leaks in feature engineering

---

## 6. Retrain Models

### Trigger Manual Training

```bash
aws sagemaker start-pipeline-execution \
  --pipeline-name sga-training-pipeline \
  --pipeline-parameters '[
    {"Name": "Segment", "Value": "never_donors"}
  ]' \
  --region us-east-1
```

Repeat for each segment: `never_donors`, `annual_fund_donors`, `leadership_donors`.

### Monitor Training Progress

```bash
# Check training job status
aws sagemaker list-training-jobs \
  --sort-by CreationTime \
  --sort-order Descending \
  --max-results 5 \
  --region us-east-1

# View training metrics
aws logs tail /aws/sagemaker/TrainingJobs \
  --since 2h \
  --region us-east-1
```

Training outputs:
- Model pickle saved to `s3://give-campus-modeling-api-prod/models/smart_ask_amounts/{school}/`
- Metrics (R2, RMSE, MAE) logged to CloudWatch and stdout
- If R2 >= threshold, model registered in Model Registry with `PendingManualApproval`

---

## 7. Approve or Reject Models

### Via AWS CLI

```bash
# List pending model versions
aws sagemaker list-model-packages \
  --model-package-group-name sga-never-donors \
  --model-approval-status PendingManualApproval \
  --region us-east-1

# Approve a model version
aws sagemaker update-model-package \
  --model-package-arn <model-package-arn> \
  --model-approval-status Approved \
  --region us-east-1

# Reject a model version
aws sagemaker update-model-package \
  --model-package-arn <model-package-arn> \
  --model-approval-status Rejected \
  --region us-east-1
```

### Via SageMaker Console

1. Open SageMaker Studio -> **Model Registry**
2. Select the package group (e.g., `sga-never-donors`)
3. Click on the pending version
4. Review training metrics (R2, RMSE, MAE)
5. Click **Approve** or **Reject**

### Model Package Groups

| Group | Segment |
|-------|---------|
| `sga-never-donors` | never_donors |
| `sga-annual-fund` | annual_fund_donors |
| `sga-leadership` | leadership_donors |


For emergencies: Follow the [ROLLBACK.md](ROLLBACK.md) procedure first, then notify the team.
