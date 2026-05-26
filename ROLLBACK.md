# Rollback Procedure: SGA ML Pipeline

Step-by-step instructions for rolling back from SageMaker to Heroku, or rolling back model versions within SageMaker.

## Table of Contents

1. [Pre-Cutover: Parallel Run Setup](#1-pre-cutover-parallel-run-setup)
2. [Cutover Procedure](#2-cutover-procedure)
3. [Emergency Rollback (< 5 minutes)](#3-emergency-rollback--5-minutes)
4. [Model Version Rollback](#4-model-version-rollback)
5. [S3 Output Protection](#5-s3-output-protection)

---

## 1. Pre-Cutover: Parallel Run Setup

During the validation period (Weeks 4-5), both Heroku and SageMaker run in parallel:

- Heroku remains the production system and sends the webhook to Rails
- SageMaker runs with `TestRun=true`, writing output to the `test_runs/` S3 prefix
- The team compares outputs daily for correctness
- Any discrepancies are documented and root-caused before cutover

### Validation Checklist

- [ ] All 3 segments pass numerical equivalence tests (tolerance 1e-6)
- [ ] Parallel run period (2 weeks) shows consistent output
- [ ] CloudWatch metrics emitting correctly
- [ ] Model Monitor baseline configured
- [ ] Team sign-off on correctness
- [ ] Client approval to proceed

---

## 2. Cutover Procedure

### Monday (Day Before Cutover)

1. Run the last manual Heroku pipeline execution
2. Verify Heroku output is correct
3. Update README with cutover date and time

### Tuesday Morning (Cutover Day)

1. **Disable Heroku scheduler** (manual step, GiveCampus team coordinates)

2. **Enable EventBridge rules** via Terraform:
   ```bash
   terraform apply \
     -var="enable_schedules=true" \
     -var-file=environments/prod.tfvars
   ```
   This requires manual approval in GitHub Actions for production.

3. **Verify EventBridge rules are active**:
   ```bash
   aws events list-rules \
     --name-prefix sga-inference \
     --region us-east-1
   ```

### Tuesday 8 AM (First Execution)

1. First SageMaker pipeline execution triggers (first segment)
2. Monitor CloudWatch logs for errors:
   ```bash
   aws logs tail /aws/sagemaker/ProcessingJobs \
     --since 30m \
     --filter-pattern "sga-inference" \
     --region us-east-1
   ```
3. Verify webhook received by Rails
4. Check S3 output matches expectations:
   ```bash
   aws s3 ls s3://give-campus-modeling-api-prod/smart_ask_amounts/schools/<school>/segments/<segment>/
   ```

### Tuesday-Wednesday (Full Execution)

1. All 3 segments execute successfully
2. Verify ask amounts returned to Rails for each segment
3. Monitor CloudWatch metrics and alarms (expect no failures)

### Thursday-Friday (Observation Period)

1. 48-hour observation period with no manual intervention
2. Review CloudWatch dashboard daily
3. Check Model Monitor for drift (should be nominal at start)
4. Team on-call for emergency rollback if needed

---

## 3. Emergency Rollback (< 5 minutes)

If SageMaker produces incorrect results after cutover, execute these steps immediately:

### Step 1: Disable EventBridge Rules (< 2 minutes)

```bash
# Apply Terraform with schedules disabled
terraform apply \
  -var="enable_schedules=false" \
  -var-file=environments/prod.tfvars -auto-approve
```

Or disable individual rules via CLI:

```bash
aws events disable-rule --name sga-inference-never-donors --region us-east-1
aws events disable-rule --name sga-inference-annual-fund --region us-east-1
aws events disable-rule --name sga-inference-leadership --region us-east-1
```

### Step 2: Re-enable Heroku Scheduler (< 1 minute)

Contact GiveCampus team (Olivier) to re-enable the Heroku scheduler.

### Step 3: Verify Heroku Output (< 2 minutes)

1. Trigger a manual Heroku pipeline run for a test school
2. Verify the output matches expectations
3. Confirm webhook delivery to Rails

### Step 4: Investigate SageMaker Issue

After Heroku is restored, investigate the SageMaker failure:

```bash
# Check recent pipeline executions
aws sagemaker list-pipeline-executions \
  --pipeline-name sga-inference-pipeline \
  --sort-by CreationTime \
  --sort-order Descending \
  --max-results 5 \
  --region us-east-1

# Check CloudWatch logs for errors
aws logs filter-log-events \
  --log-group-name /aws/sagemaker/ProcessingJobs \
  --start-time $(date -d '2 hours ago' +%s000) \
  --filter-pattern "ERROR" \
  --region us-east-1

# Check CloudWatch alarms
aws cloudwatch describe-alarms \
  --alarm-name-prefix SGA \
  --state-value ALARM \
  --region us-east-1
```

---

## 4. Model Version Rollback

If a newly trained model produces poor predictions but the pipeline infrastructure is working correctly:

### Step 1: Identify the Bad Model Version

```bash
aws sagemaker list-model-packages \
  --model-package-group-name sga-never-donors \
  --model-approval-status Approved \
  --sort-by CreationTime \
  --sort-order Descending \
  --region us-east-1
```

### Step 2: Reject the Current (Bad) Version

```bash
aws sagemaker update-model-package \
  --model-package-arn <bad-version-arn> \
  --model-approval-status Rejected \
  --region us-east-1
```

### Step 3: Verify Previous Version is Active

The previous `Approved` version automatically becomes the active model. The next inference run will load the previous version.

```bash
# Confirm the previous version is still Approved
aws sagemaker list-model-packages \
  --model-package-group-name sga-never-donors \
  --model-approval-status Approved \
  --region us-east-1
```

### Step 4: Trigger a Test Run

```bash
aws sagemaker start-pipeline-execution \
  --pipeline-name sga-inference-pipeline \
  --pipeline-parameters '[
    {"Name": "SchoolName", "Value": "test_school"},
    {"Name": "SegmentId", "Value": "never_donors"},
    {"Name": "TestRun", "Value": "true"}
  ]' \
  --region us-east-1
```

Verify the output is correct before allowing production runs.

---

## 5. S3 Output Protection

By default, output files are overwritten on each run (matching Heroku behavior). The output path is:

```
s3://give-campus-modeling-api-prod/smart_ask_amounts/schools/{school}/segments/{segment}/ask_amounts.json
```

### Enable S3 Versioning (Optional)

If output preservation is needed, enable S3 versioning on the output prefix via Terraform. This allows recovery of previous outputs even after they are overwritten.

```bash
# Check if versioning is enabled
aws s3api get-bucket-versioning \
  --bucket give-campus-modeling-api-prod \
  --region us-east-1

# List previous versions of an output file
aws s3api list-object-versions \
  --bucket give-campus-modeling-api-prod \
  --prefix smart_ask_amounts/schools/<school>/segments/<segment>/ask_amounts.json \
  --region us-east-1
```

### Recover a Previous Output Version

```bash
# Download a specific version
aws s3api get-object \
  --bucket give-campus-modeling-api-prod \
  --key smart_ask_amounts/schools/<school>/segments/<segment>/ask_amounts.json \
  --version-id <version-id> \
  recovered_output.json \
  --region us-east-1
```
