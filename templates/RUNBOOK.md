<!--
TEMPLATE: Operational Runbook
PURPOSE: Day-to-day operational procedures. Reader is the on-call
         engineer, an operator running a manual job, or a developer
         debugging a production issue.
HOW TO USE: One numbered section per recurring operational task. For
            each: state what triggers the task, give copy-pasteable
            commands, and include a verification or "did it work?"
            step. Add a "Debug Common Errors" section for known issues.
            Delete this comment block before publishing.
-->

# Operational Runbook: {{PROJECT_NAME}}

{{ONE_PARAGRAPH_OVERVIEW: What this runbook covers. Who should read it.}}

## Table of Contents

1. [Trigger {{PRIMARY_OPERATION}}](#1-trigger-primary-operation)
2. [Check Logs](#2-check-logs)
3. [Inspect Metrics and Dashboard](#3-inspect-metrics-and-dashboard)
4. [Roll Back](#4-roll-back)
5. [Debug Common Errors](#5-debug-common-errors)
6. [{{MAINTENANCE_OPERATION_1}}](#6-maintenance-operation-1)
7. [{{MAINTENANCE_OPERATION_2}}](#7-maintenance-operation-2)
8. [Contact List](#8-contact-list)

---

## 1. Trigger {{PRIMARY_OPERATION}}

### Via CLI

```bash
{{TRIGGER_COMMAND}}
```

### Via {{UI_OR_CONSOLE}}

1. {{UI_STEP_1}}
2. {{UI_STEP_2}}
3. {{UI_STEP_3}}
4. {{UI_STEP_4}}

### {{SAFE_MODE_OR_TEST_MODE_VARIANT}}

{{WHEN_AND_WHY_TO_USE_SAFE_MODE}}

```bash
{{SAFE_MODE_COMMAND}}
```

### Check Execution Status

```bash
{{LIST_EXECUTIONS_COMMAND}}
```

```bash
{{DESCRIBE_EXECUTION_COMMAND}}
```

---

## 2. Check Logs

### Log Destinations

| Component | Log Location |
|-----------|--------------|
| {{COMPONENT}} | `{{LOG_PATH_OR_GROUP}}` |
| {{COMPONENT}} | `{{LOG_PATH_OR_GROUP}}` |
| {{COMPONENT}} | `{{LOG_PATH_OR_GROUP}}` |
| {{COMPONENT}} | `{{LOG_PATH_OR_GROUP}}` |

### View Logs via CLI

```bash
{{TAIL_LOGS_COMMAND}}
```

```bash
{{SEARCH_LOGS_FOR_ERRORS_COMMAND}}
```

### View Logs via {{UI_OR_CONSOLE}}

1. {{UI_STEP_1}}
2. {{UI_STEP_2}}
3. {{UI_STEP_3}}

---

## 3. Inspect Metrics and Dashboard

### Dashboard

Dashboard name: **{{DASHBOARD_NAME}}**

The dashboard shows:
- {{PANEL_OR_METRIC_DESCRIPTION}}
- {{PANEL_OR_METRIC_DESCRIPTION}}
- {{PANEL_OR_METRIC_DESCRIPTION}}
- {{PANEL_OR_METRIC_DESCRIPTION}}

### Key Metrics

| Metric | Namespace / Source | What It Tells You |
|--------|--------------------|-------------------|
| {{METRIC_NAME}} | {{SOURCE}} | {{INTERPRETATION}} |
| {{METRIC_NAME}} | {{SOURCE}} | {{INTERPRETATION}} |
| {{METRIC_NAME}} | {{SOURCE}} | {{INTERPRETATION}} |
| {{METRIC_NAME}} | {{SOURCE}} | {{INTERPRETATION}} |
| {{METRIC_NAME}} | {{SOURCE}} | {{INTERPRETATION}} |

### Query Metrics via CLI

```bash
{{METRIC_QUERY_COMMAND}}
```

### Alarms

| Alarm | Condition | Action |
|-------|-----------|--------|
| {{ALARM_NAME}} | {{CONDITION}} | {{ACTION_ON_FIRE}} |
| {{ALARM_NAME}} | {{CONDITION}} | {{ACTION_ON_FIRE}} |
| {{ALARM_NAME}} | {{CONDITION}} | {{ACTION_ON_FIRE}} |
| {{ALARM_NAME}} | {{CONDITION}} | {{ACTION_ON_FIRE}} |

---

## 4. Roll Back

### Disable {{TRIGGER_OR_SCHEDULER}} ({{TIME_BUDGET}})

```bash
{{DISABLE_COMMAND}}
```

{{WHAT_THIS_DISABLES_DESCRIPTION}}

### Re-enable {{LEGACY_OR_PREVIOUS_SYSTEM}}

1. {{STEP_1}}
2. {{STEP_2}}
3. {{STEP_3}}

### {{VERSION_OR_ARTIFACT}} Rollback

```bash
{{LIST_VERSIONS_COMMAND}}
```

```bash
{{REVERT_COMMAND}}
```

{{HOW_PREVIOUS_VERSION_TAKES_OVER}}

See [ROLLBACK.md](ROLLBACK.md) for the full step-by-step procedure.

---

## 5. Debug Common Errors

<!-- For each common error: symptom, diagnosis steps, resolution.
     Add or remove subsections to match the actual failure modes. -->

### {{ERROR_NAME_1}}

**Symptom**: {{ERROR_MESSAGE_OR_OBSERVED_BEHAVIOR}}

**Diagnosis**:
1. {{DIAGNOSIS_STEP}}
2. {{DIAGNOSIS_STEP}}
3. {{DIAGNOSIS_STEP}}

```bash
{{DIAGNOSIS_COMMAND}}
```

**Resolution**: {{RESOLUTION_STEPS}}

### {{ERROR_NAME_2}}

**Symptom**: {{ERROR_MESSAGE_OR_OBSERVED_BEHAVIOR}}

**Diagnosis**:
1. {{DIAGNOSIS_STEP}}
2. {{DIAGNOSIS_STEP}}
3. {{DIAGNOSIS_STEP}}

```bash
{{DIAGNOSIS_COMMAND}}
```

**Resolution**: {{RESOLUTION_STEPS}}

### {{ERROR_NAME_3}}

**Symptom**: {{ERROR_MESSAGE_OR_OBSERVED_BEHAVIOR}}

**Diagnosis**:
1. {{DIAGNOSIS_STEP}}
2. {{DIAGNOSIS_STEP}}
3. {{DIAGNOSIS_STEP}}

```bash
{{DIAGNOSIS_COMMAND}}
```

**Resolution**: {{RESOLUTION_STEPS}}

### {{ERROR_NAME_4}} (Resource Exhaustion)

**Symptom**: {{ERROR_MESSAGE_OR_OBSERVED_BEHAVIOR}}

**Diagnosis**: {{KNOWN_CAUSES}}

**Resolution**:
1. {{RESOLUTION_STEP}}
2. {{RESOLUTION_STEP}}
3. {{RESOLUTION_STEP}}

---

## 6. {{MAINTENANCE_OPERATION_1}}

<!-- e.g., "Retrain Models", "Run Database Migration", "Rotate Credentials". -->

### Trigger {{MAINTENANCE_OPERATION_1}}

```bash
{{COMMAND}}
```

{{INSTRUCTIONS_FOR_REPEATING_PER_TENANT_OR_VARIANT}}

### Monitor Progress

```bash
{{STATUS_COMMAND}}
```

```bash
{{LOG_COMMAND}}
```

{{OUTPUTS_OR_ARTIFACTS_PRODUCED}}

---

## 7. {{MAINTENANCE_OPERATION_2}}

<!-- e.g., "Approve or Reject Models", "Promote Release", "Cut Backup". -->

### Via CLI

```bash
{{LIST_COMMAND}}
```

```bash
{{APPROVE_OR_PROMOTE_COMMAND}}
```

```bash
{{REJECT_OR_DEMOTE_COMMAND}}
```

### Via {{UI_OR_CONSOLE}}

1. {{UI_STEP_1}}
2. {{UI_STEP_2}}
3. {{UI_STEP_3}}
4. {{UI_STEP_4}}

### {{RELATED_TABLE_TITLE}}

| {{KEY}} | {{VALUE}} |
|---------|-----------|
| {{ROW}} | {{VALUE}} |
| {{ROW}} | {{VALUE}} |
| {{ROW}} | {{VALUE}} |

---

## 8. Contact List

<!-- Optional. Names + roles + how to reach them, for escalation
     during incidents. Keep this section if you have a defined on-call
     rotation or named owners; delete otherwise. Avoid putting personal
     contact info (phone numbers, personal emails) in public repos. -->

| Role | Owner | Contact |
|------|-------|---------|
| {{ROLE}} | {{NAME_OR_TEAM}} | {{CHANNEL}} |
| {{ROLE}} | {{NAME_OR_TEAM}} | {{CHANNEL}} |
| {{ROLE}} | {{NAME_OR_TEAM}} | {{CHANNEL}} |

For emergencies: follow the [ROLLBACK.md](ROLLBACK.md) procedure first,
then notify the team.
