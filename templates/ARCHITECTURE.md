<!--
TEMPLATE: Architecture deep dive
PURPOSE: Detailed component-level description of the system. Reader is
         a new engineer or reviewer who wants to understand "how it
         actually works" beyond the README's overview.
HOW TO USE: One section per major component. For each, describe:
            (1) what it does, (2) what it depends on, (3) the key files
            or classes, (4) any non-obvious behavior or invariants.
            Add or remove component sections to match the actual system.
            Delete this comment block before publishing.
-->

# Architecture: {{PROJECT_NAME}}

{{ONE_PARAGRAPH_SUMMARY: What this document covers, and what the system
does at a high level. 2-4 sentences.}}

## System Overview

{{SYSTEM_OVERVIEW: A short paragraph describing the system's purpose,
the runtime model (batch, request/response, streaming, scheduled, etc.),
and how the major pieces fit together. This is the reader's mental model.}}

```mermaid
flowchart TD
    {{TRIGGER_A}} --> {{COMPONENT_1}}
    {{TRIGGER_B}} --> {{COMPONENT_2}}
    {{COMPONENT_1}} --> {{DATASTORE_A}}
    {{COMPONENT_1}} --> {{DATASTORE_B}}
    {{COMPONENT_1}} --> {{OBSERVABILITY}}
    {{COMPONENT_1}} --> {{EXTERNAL_SYSTEM}}
    {{COMPONENT_2}} --> {{DATASTORE_A}}
    {{COMPONENT_2}} --> {{REGISTRY}}
    {{OBSERVABILITY}} --> {{ALERTING}}
```

<!-- This is the system-level diagram. Show all major components and the
     data/control flow between them. It should agree with the README
     diagram but include more detail. -->

## Component Details

<!-- Below: one numbered section per major component. Keep the numbering
     consistent so other docs (RUNBOOK, DEVOPS_HANDOFF) can reference
     "Section 3" etc. Delete sections that don't apply. Add more as
     needed. -->

### 1. {{COMPONENT_1_NAME}} (`{{PATH_TO_COMPONENT_1}}`)

{{COMPONENT_1_DESCRIPTION: What this component does and why it exists.
Name its inputs, outputs, and any external systems it talks to.}}

- **{{SUBCOMPONENT_OR_INPUT}}**: {{DESCRIPTION}}
- **{{SUBCOMPONENT_OR_INPUT}}**: {{DESCRIPTION}}
- **{{SUBCOMPONENT_OR_INPUT}}**: {{DESCRIPTION}}

{{OPTIONAL_CODE_OR_FILE_REFERENCE: e.g., "Logic is centralized in
`path/to/file.py`."}}

### 2. {{COMPONENT_2_NAME}} (`{{PATH_TO_COMPONENT_2}}`)

{{COMPONENT_2_DESCRIPTION}}

- **{{KEY_BEHAVIOR_1}}**: {{DESCRIPTION_OF_LOGIC_OR_TRANSFORMATION}}
- **{{KEY_BEHAVIOR_2}}**: {{DESCRIPTION_OF_LOGIC_OR_TRANSFORMATION}}
- **{{KEY_BEHAVIOR_3}}**: {{DESCRIPTION_OF_LOGIC_OR_TRANSFORMATION}}

### 3. {{COMPONENT_3_NAME}} (`{{PATH_TO_COMPONENT_3}}`)

{{COMPONENT_3_DESCRIPTION: The "core" component — likely the longest
section. Break into sub-files or sub-modules.}}

**{{SUBMODULE_A}}** (`{{FILE}}`):
1. {{STEP_OR_RESPONSIBILITY}}
2. {{STEP_OR_RESPONSIBILITY}}
3. {{STEP_OR_RESPONSIBILITY}}
4. {{STEP_OR_RESPONSIBILITY}}

**{{SUBMODULE_B}}** (`{{FILE}}`):
- {{RESPONSIBILITY_OR_CONFIG_KEY}}
- {{RESPONSIBILITY_OR_CONFIG_KEY}}
- {{RESPONSIBILITY_OR_CONFIG_KEY}}

**{{SUBMODULE_C}}** (`{{FILE}}`):
- {{KEY_FUNCTION_OR_BEHAVIOR}}
- {{KEY_FUNCTION_OR_BEHAVIOR}}
- {{NON_OBVIOUS_INVARIANT_OR_GOTCHA}}

**{{SUBMODULE_D}}** (`{{FILE}}`):
- {{KEY_FUNCTION_OR_BEHAVIOR}}
- {{KEY_FUNCTION_OR_BEHAVIOR}}

### 4. {{COMPONENT_4_NAME}} (`{{PATH_TO_COMPONENT_4}}`)

{{COMPONENT_4_DESCRIPTION}}

**{{SUBMODULE}}** (`{{FILE}}`):
- {{BEHAVIOR_DESCRIPTION}}
- {{BEHAVIOR_DESCRIPTION}}

### 5. {{ORCHESTRATION_LAYER_NAME}} (`{{PATH}}`)

{{ORCHESTRATION_DESCRIPTION: How the components are wired together,
scheduled, or composed. Describe the orchestration tool (Airflow,
SageMaker Pipelines, Step Functions, K8s, cron, etc.) and the shape of
each pipeline.}}

**{{PIPELINE_1_NAME}}** (`{{FILE}}`):
- Parameters: {{PARAM_LIST}}
- {{STEP_NAME}}: {{STEP_DESCRIPTION_AND_CONFIG}}
- {{STEP_NAME}}: {{STEP_DESCRIPTION_AND_CONFIG}}

**{{PIPELINE_2_NAME}}** (`{{FILE}}`):
- Parameters: {{PARAM_LIST}}
- {{STEP_NAME}}: {{STEP_DESCRIPTION_AND_CONFIG}}
- {{STEP_NAME}}: {{STEP_DESCRIPTION_AND_CONFIG}}

### 6. {{AUXILIARY_SERVICE_NAME}} (`{{PATH}}`)

{{AUXILIARY_SERVICE_DESCRIPTION: e.g., a Lambda, sidecar, worker, or
helper service. Delete if not applicable.}}

- {{RESPONSIBILITY}}
- {{RESPONSIBILITY}}
- {{RESPONSIBILITY}}

### 7. Infrastructure ({{IAC_TOOL}})

{{INFRA_DESCRIPTION: How the infrastructure is defined and where it
lives. Name the IaC tool (Terraform, CloudFormation, Pulumi, CDK, etc.)
and describe the module structure.}}

| Module | Purpose |
|--------|---------|
| `{{MODULE_NAME}}` | {{WHAT_IT_PROVISIONS}} |
| `{{MODULE_NAME}}` | {{WHAT_IT_PROVISIONS}} |
| `{{MODULE_NAME}}` | {{WHAT_IT_PROVISIONS}} |
| `{{MODULE_NAME}}` | {{WHAT_IT_PROVISIONS}} |

{{STATE_AND_ENVIRONMENT_NOTES: How state is stored, how environments
(dev/staging/prod) differ.}}

### 8. CI/CD (`{{CI_PATH}}`)

**{{PIPELINE_FILE_1}}** ({{TRIGGER}}):
1. {{JOB_NAME}}: {{WHAT_IT_DOES}}
2. {{JOB_NAME}}: {{WHAT_IT_DOES}}

**{{PIPELINE_FILE_2}}** ({{TRIGGER}}):
1. {{JOB_NAME}}: {{WHAT_IT_DOES}}

### 9. Observability

**Metrics**:
- Namespace `{{METRIC_NAMESPACE_1}}`: {{METRIC_LIST}}
- Namespace `{{METRIC_NAMESPACE_2}}`: {{METRIC_LIST}}
- Dimensions: {{DIMENSION_LIST}}

**Alarms**:
- {{ALARM_NAME}} ({{CONDITION}})
- {{ALARM_NAME}} ({{CONDITION}})
- {{ALARM_NAME}} ({{CONDITION}})

**Dashboards**: {{DASHBOARD_DESCRIPTION}}

**Logging**: {{LOG_DESTINATIONS_AND_FORMAT}}

**Alerting**: {{ALERT_CHANNEL_AND_ROUTING}}

### 10. Error Handling

| Error | Handler | Outcome |
|-------|---------|---------|
| {{ERROR_CONDITION}} | {{HANDLER_OR_EXCEPTION_TYPE}} | {{WHAT_HAPPENS}} |
| {{ERROR_CONDITION}} | {{HANDLER_OR_EXCEPTION_TYPE}} | {{WHAT_HAPPENS}} |
| {{ERROR_CONDITION}} | {{HANDLER_OR_EXCEPTION_TYPE}} | {{WHAT_HAPPENS}} |
| {{ERROR_CONDITION}} | {{HANDLER_OR_EXCEPTION_TYPE}} | {{WHAT_HAPPENS}} |
| {{ERROR_CONDITION}} | {{HANDLER_OR_EXCEPTION_TYPE}} | {{WHAT_HAPPENS}} |

{{RETRY_AND_RESILIENCE_NOTES: Document retry policies, circuit breakers,
backoff strategy, and any global resilience patterns.}}
