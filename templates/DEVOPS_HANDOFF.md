<!--
TEMPLATE: DevOps Handoff
PURPOSE: A handoff document for the operations team that owns deployment
         and cutover. Lists every task needed to take the project from
         "code complete" to "running in production."
HOW TO USE: This document is task-driven. Each "Task N" is a discrete
            action with a verification step and (where relevant) a list
            of blockers. Keep tasks ordered by dependency. Mark each
            with the verification criteria that proves it is done.
            Delete this comment block before publishing.
-->

# DevOps Handoff: {{PROJECT_NAME}} Deployment

{{ONE_PARAGRAPH_OVERVIEW: What this document covers. What state the
project is in (code complete, infra applied, etc.) and what the handoff
includes (container deploy, data wiring, cutover, etc.). 2-4 sentences.}}

---

## Account / Environment Layout

<!-- Describe the accounts, environments, or namespaces involved. Delete
     this section for single-environment projects. -->

| {{ACCOUNT_OR_ENV}} | Purpose | What Lives There |
|--------------------|---------|------------------|
| **{{NAME}}** | {{PURPOSE}} | {{RESOURCES}} |
| **{{NAME}}** | {{PURPOSE}} | {{RESOURCES}} |
| **{{NAME}}** | {{PURPOSE}} | {{RESOURCES}} |

{{CROSS_ACCOUNT_OR_CROSS_ENV_ACCESS_NOTES: What service in one
account/env needs to reach what in another, and what permissions are
required.}}

---

## IAM / Access Roles

<!-- List the roles/service accounts/identities required, who manages
     them, and what trusts/permissions they need. Delete if not
     applicable. -->

| Role | Name Pattern | Purpose | Trust |
|------|--------------|---------|-------|
| {{ROLE_PURPOSE}} | `{{NAME_PATTERN}}` | {{WHAT_IT_DOES}} | {{TRUSTED_PRINCIPAL}} |
| {{ROLE_PURPOSE}} | `{{NAME_PATTERN}}` | {{WHAT_IT_DOES}} | {{TRUSTED_PRINCIPAL}} |
| {{ROLE_PURPOSE}} | `{{NAME_PATTERN}}` | {{WHAT_IT_DOES}} | {{TRUSTED_PRINCIPAL}} |

### {{KEY_ROLE_NAME}} Permissions

{{KEY_ROLE_PERMISSIONS_DESCRIPTION: List the least-privilege permissions
this role needs, grouped by service.}}

- **{{SERVICE_A}}**: {{PERMISSIONS}}
- **{{SERVICE_B}}**: {{PERMISSIONS}}
- **{{SERVICE_C}}**: {{PERMISSIONS}}

### Cross-Account / Cross-Boundary Access

<!-- Include policy snippets if cross-account access is required.
     Delete this section otherwise. -->

```json
{
  "Sid": "{{POLICY_STATEMENT_ID}}",
  "Effect": "Allow",
  "Principal": {
    "{{PRINCIPAL_TYPE}}": "{{PRINCIPAL_ARN_OR_ID}}"
  },
  "Action": [{{ACTION_LIST}}],
  "Resource": [{{RESOURCE_LIST}}]
}
```

---

## Current State of Data / Inputs

{{DATA_CURRENT_STATE: Describe where the project's inputs currently
live, what format they are in, and any caveats (e.g., not partitioned,
schema in transition, written by a legacy job). This is the section
that prevents the handoff team from making wrong assumptions.}}

```
{{INPUT_LOCATION_OR_LAYOUT}}
```

{{OUTPUT_LOCATION_DESCRIPTION: Where the project writes to. Include any
naming conventions or pathing rules.}}

```
{{OUTPUT_LOCATION_OR_LAYOUT}}
```

---

## Deliverable Status

<!-- A status table for each deliverable in the SOW or scope. Optional —
     delete if no formal deliverable list. -->

| Deliverable | Status | What's Left |
|-------------|--------|-------------|
| {{DELIVERABLE}} | {{STATUS}} | {{REMAINING_WORK}} |
| {{DELIVERABLE}} | {{STATUS}} | {{REMAINING_WORK}} |
| {{DELIVERABLE}} | {{STATUS}} | {{REMAINING_WORK}} |

---

## Task 1: {{TASK_1_NAME}}

{{TASK_1_DESCRIPTION: What needs to be done and why. Name the actor
(GitHub Actions, ops team, specific person, etc.) if not obvious.}}

| {{CONFIG_KEY}} | Value | Source |
|----------------|-------|--------|
| `{{KEY}}` | {{VALUE_OR_PATTERN}} | {{WHERE_TO_GET_IT}} |
| `{{KEY}}` | {{VALUE_OR_PATTERN}} | {{WHERE_TO_GET_IT}} |

**Verify**: {{VERIFICATION_CRITERIA}}

---

## Task 2: {{TASK_2_NAME}}

{{TASK_2_DESCRIPTION}}

```bash
{{COMMAND_OR_PROCEDURE}}
```

**Verify**: {{VERIFICATION_CRITERIA}}

---

## Task 3: {{TASK_3_NAME}} (Connectivity Check)

{{TASK_3_DESCRIPTION: Often a connectivity or permission test.}}

```bash
{{TEST_COMMAND}}
```

**If {{FAILURE_MODE}}**: {{REMEDIATION_INSTRUCTION}}

---

## Task 4: {{TASK_4_NAME}}

{{TASK_4_DESCRIPTION}}

```bash
{{COMMAND_OR_PROCEDURE}}
```

**If {{FAILURE_MODE}}**: {{REMEDIATION_INSTRUCTION}}

**BLOCKED ON**: {{BLOCKER_DESCRIPTION_IF_ANY}}

---

## Task 5: {{TASK_5_NAME}} (Secrets / Configuration)

{{TASK_5_DESCRIPTION: e.g., verifying that secrets are populated.}}

```bash
{{COMMAND}}
```

Required values:
- `{{SECRET_KEY}}` — {{WHAT_IT_IS_AND_WHO_OWNS_IT}}
- `{{SECRET_KEY}}` — {{WHAT_IT_IS_AND_WHO_OWNS_IT}}

**BLOCKED ON**: {{BLOCKER_DESCRIPTION_IF_ANY}}

---

## Task 6: Collect Configuration Values

Get these from {{SOURCE_OWNER}} before proceeding:

| Config | Example | Source |
|--------|---------|--------|
| {{CONFIG_KEY}} | `{{EXAMPLE_VALUE}}` | {{WHERE_TO_GET_IT}} |
| {{CONFIG_KEY}} | `{{EXAMPLE_VALUE}}` | {{WHERE_TO_GET_IT}} |
| {{CONFIG_KEY}} | `{{EXAMPLE_VALUE}}` | {{WHERE_TO_GET_IT}} |
| {{CONFIG_KEY}} | **PENDING** | {{WHO_IS_PROVIDING}} |

{{OPTIONAL_CALLOUT: Any "note on X" items the ops team needs to know
about — e.g., a small code change needed if config differs from default
assumption.}}

---

## Task 7: {{TASK_7_NAME}} (Register / Deploy Pipelines or Services)

{{TASK_7_DESCRIPTION}}

```{{LANG}}
{{REGISTRATION_OR_DEPLOY_CODE}}
```

**Verify**: {{VERIFICATION_CRITERIA}}

---

## Task 8: Smoke Test (Safe Mode)

{{SMOKE_TEST_DESCRIPTION: A first run in test/dry-run mode that exercises
the full path but does not affect production.}}

```bash
{{SMOKE_TEST_COMMAND}}
```

**Verify**:
- [ ] {{CHECK_1}}
- [ ] {{CHECK_2}}
- [ ] {{CHECK_3}}
- [ ] {{CHECK_4}}
- [ ] {{CHECK_5}}

**If it fails**, check in this order:
1. {{COMMON_FAILURE_1_AND_HOW_TO_DIAGNOSE}}
2. {{COMMON_FAILURE_2_AND_HOW_TO_DIAGNOSE}}
3. {{COMMON_FAILURE_3_AND_HOW_TO_DIAGNOSE}}
4. {{COMMON_FAILURE_4_AND_HOW_TO_DIAGNOSE}}
5. {{LOOK_AT_LOGS_INSTRUCTION}}

---

## Task 9: End-to-End Test (Live Mode)

**BLOCKED ON**: {{ANY_REMAINING_BLOCKERS}}

```bash
{{END_TO_END_COMMAND}}
```

**Verify**:
- [ ] {{CHECK_1}}
- [ ] {{CHECK_2}}
- [ ] {{CHECK_3}}
- [ ] {{CHECK_4}}

---

## Task 10: {{TASK_10_NAME}} (Scale / Multi-Instance)

{{TASK_10_DESCRIPTION: Often "run for all tenants / segments / regions"
once a single-instance run succeeds.}}

```bash
{{LOOP_OR_BATCH_COMMAND}}
```

**Verify**: {{VERIFICATION_CRITERIA}}

---

## Task 11: Cutover

**DO NOT START without explicit go-ahead from {{APPROVERS}}.**

{{CUTOVER_PROCEDURE: The actual production cutover. Reference ROLLBACK.md
for emergency rollback.}}

```bash
{{CUTOVER_COMMAND}}
```

**Emergency rollback** ({{TIME_BUDGET}}):

```bash
{{EMERGENCY_ROLLBACK_COMMAND}}
```

See [ROLLBACK.md](ROLLBACK.md) for the full procedure.

---

## Task 12: Parallel Run Validation

<!-- Delete this section if there is no legacy system to run alongside. -->

{{PARALLEL_RUN_DESCRIPTION: How to run the new system alongside the old
one for a validation period. Define duration, what to compare, and the
criteria for cutover.}}

- {{NEW_SYSTEM}} runs with {{SAFE_MODE_FLAG}}
- {{LEGACY_SYSTEM}} remains production
- Compare outputs {{FREQUENCY}}
- When outputs match consistently for {{DURATION}}, proceed to cutover (Task 11)

---

## Pending Decisions / Blockers

| What | Who | Status |
|------|-----|--------|
| {{ITEM}} | {{OWNER}} | {{STATUS}} |
| {{ITEM}} | {{OWNER}} | {{STATUS}} |
| {{ITEM}} | {{OWNER}} | {{STATUS}} |

---

## Out of Scope

<!-- Items that were discussed but explicitly excluded from this
     handoff. Prevents scope creep and sets expectations. -->

- {{OUT_OF_SCOPE_ITEM}}
- {{OUT_OF_SCOPE_ITEM}}
- {{OUT_OF_SCOPE_ITEM}}

{{OPTIONAL_NOTE: e.g., "Architecture supports all of it. Follow-on
engagement, not a rebuild."}}

---

## File Reference

| What | Where |
|------|-------|
| {{ARTIFACT_NAME}} | `{{PATH}}` |
| {{ARTIFACT_NAME}} | `{{PATH}}` |
| {{ARTIFACT_NAME}} | `{{PATH}}` |
| {{ARTIFACT_NAME}} | `{{PATH}}` |
| Rollback procedure | `ROLLBACK.md` |
| Operational runbook | `RUNBOOK.md` |
| Architecture | `ARCHITECTURE.md` |
