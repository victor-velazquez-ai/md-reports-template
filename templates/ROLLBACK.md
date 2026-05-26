<!--
TEMPLATE: Rollback Procedure
PURPOSE: How to safely roll back the project — from the new system to
         the legacy one, or to a previous version of the new system.
         This is the doc the on-call engineer opens at 2 AM.
HOW TO USE: Write rollback steps as numbered, copy-pasteable commands.
            State the expected time-budget for each step. Include
            verification at each stage. Optimize for clarity under
            stress, not for elegance.
            Delete this comment block before publishing.
-->

# Rollback Procedure: {{PROJECT_NAME}}

{{ONE_PARAGRAPH_SUMMARY: What this document covers (cutover rollback,
version rollback, data rollback). Who should read it (on-call, ops,
release manager).}}

## Table of Contents

1. [Pre-Cutover: Parallel Run Setup](#1-pre-cutover-parallel-run-setup)
2. [Cutover Procedure](#2-cutover-procedure)
3. [Emergency Rollback ({{TIME_BUDGET}})](#3-emergency-rollback)
4. [{{VERSION_OR_ARTIFACT}} Rollback](#4-version-rollback)
5. [{{DATA_OR_OUTPUT}} Protection / Recovery](#5-data-protection)

---

## 1. Pre-Cutover: Parallel Run Setup

{{PARALLEL_RUN_OVERVIEW: How the new and old systems run side-by-side
during validation. Reference the period and the comparison strategy.}}

- {{LEGACY_SYSTEM}} remains the production system
- {{NEW_SYSTEM}} runs with {{SAFE_MODE_FLAG}}, writing to {{TEST_LOCATION}}
- The team compares outputs {{FREQUENCY}}
- Any discrepancies are documented and root-caused before cutover

### Validation Checklist

- [ ] {{VALIDATION_CRITERIA_1}}
- [ ] {{VALIDATION_CRITERIA_2}}
- [ ] {{VALIDATION_CRITERIA_3}}
- [ ] {{VALIDATION_CRITERIA_4}}
- [ ] Team sign-off on correctness
- [ ] {{STAKEHOLDER}} approval to proceed

---

## 2. Cutover Procedure

<!-- Day-by-day or phase-by-phase plan. Calendar references should be
     specific to the project — replace these placeholders with the
     actual schedule. -->

### {{DAY_MINUS_1}} (Day Before Cutover)

1. {{PREP_STEP_1}}
2. {{PREP_STEP_2}}
3. {{PREP_STEP_3}}

### {{CUTOVER_DAY_MORNING}}

1. **{{ACTION_1}}** ({{OWNER}}):

   {{ACTION_1_DESCRIPTION}}

2. **{{ACTION_2}}**:

   ```bash
   {{COMMAND}}
   ```

   {{ANY_APPROVALS_OR_GATES_NEEDED}}

3. **Verify {{ACTION_2}}**:

   ```bash
   {{VERIFICATION_COMMAND}}
   ```

### {{CUTOVER_DAY_FIRST_EXECUTION}}

1. {{FIRST_EXECUTION_DESCRIPTION}}
2. Monitor logs for errors:

   ```bash
   {{LOG_TAIL_COMMAND}}
   ```

3. Verify {{DOWNSTREAM_OUTCOME}}
4. Check output matches expectations:

   ```bash
   {{OUTPUT_CHECK_COMMAND}}
   ```

### {{CUTOVER_DAY_FULL_RUN}}

1. {{FULL_RUN_DESCRIPTION}}
2. Verify {{DOWNSTREAM_OUTCOME}} for {{EACH_TENANT_OR_SEGMENT_OR_REGION}}
3. Monitor metrics and alarms (expect no failures)

### Observation Period

1. {{HOURS}}-hour observation period with no manual intervention
2. Review dashboard {{CADENCE}}
3. {{ADDITIONAL_OBSERVABILITY_CHECKS}}
4. Team on-call for emergency rollback if needed

---

## 3. Emergency Rollback

**Time budget**: {{TIME_BUDGET}}

If {{NEW_SYSTEM}} produces incorrect results after cutover, execute these
steps immediately:

### Step 1: Disable {{NEW_SYSTEM}} Triggers ({{TIME_FOR_THIS_STEP}})

```bash
{{DISABLE_COMMAND}}
```

{{OPTIONAL_ALTERNATIVE_PATH: If the primary command path is blocked,
how to disable manually.}}

```bash
{{ALTERNATIVE_DISABLE_COMMAND}}
```

### Step 2: Re-enable {{LEGACY_SYSTEM}} ({{TIME_FOR_THIS_STEP}})

{{HOW_TO_REVERT_TO_LEGACY: who to contact, what to flip.}}

### Step 3: Verify {{LEGACY_SYSTEM}} Output ({{TIME_FOR_THIS_STEP}})

1. Trigger a manual {{LEGACY_SYSTEM}} run for a test case
2. Verify the output matches expectations
3. Confirm {{DOWNSTREAM_DELIVERY_CONFIRMATION}}

### Step 4: Investigate {{NEW_SYSTEM}} Issue

After {{LEGACY_SYSTEM}} is restored, investigate the failure:

```bash
{{LIST_RECENT_EXECUTIONS_COMMAND}}
```

```bash
{{LOG_FILTER_COMMAND}}
```

```bash
{{ALARM_STATUS_COMMAND}}
```

---

## 4. {{VERSION_OR_ARTIFACT}} Rollback

<!-- Use this section to document how to roll back to a previous build,
     model version, container image, or schema. Delete if not
     applicable. -->

If {{TYPE_OF_REGRESSION}} but the infrastructure is healthy:

### Step 1: Identify the Bad {{ARTIFACT}}

```bash
{{LIST_VERSIONS_COMMAND}}
```

### Step 2: {{REVERT_ACTION}} ({{HOW_TO_MARK_BAD}})

```bash
{{REVERT_COMMAND}}
```

### Step 3: Verify Previous Version Is Active

{{HOW_PREVIOUS_VERSION_TAKES_OVER: Is it automatic? Does it require
re-deploy? Re-trigger?}}

```bash
{{VERIFY_ACTIVE_VERSION_COMMAND}}
```

### Step 4: Trigger a Test Run

```bash
{{TEST_RUN_COMMAND}}
```

Verify the output is correct before allowing production runs.

---

## 5. {{DATA_OR_OUTPUT}} Protection

<!-- How outputs/data are preserved or recoverable. Delete if not
     applicable. -->

{{DEFAULT_BEHAVIOR: e.g., "Outputs are overwritten on each run." or
"All writes are append-only."}}

The output location:

```
{{OUTPUT_PATH_TEMPLATE}}
```

### Enable {{PROTECTION_MECHANISM}} (Optional)

{{HOW_TO_ENABLE_VERSIONING_OR_BACKUPS}}

```bash
{{CHECK_PROTECTION_STATUS_COMMAND}}
```

```bash
{{LIST_PREVIOUS_VERSIONS_COMMAND}}
```

### Recover a Previous {{ARTIFACT}}

```bash
{{RECOVERY_COMMAND}}
```
