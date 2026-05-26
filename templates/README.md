<!--
TEMPLATE: Project README
PURPOSE: Top-level introduction to the project. First doc anyone reads.
HOW TO USE: Replace every {{PLACEHOLDER}} with project-specific content.
            Delete or expand sections that don't apply. Keep section ORDER
            (overview -> architecture -> setup -> structure -> config ->
            deploy -> ops links -> dependencies). Keep tables and Mermaid
            diagrams; they communicate structure faster than prose.
            Delete this comment block before publishing.
-->

# {{PROJECT_NAME}}

{{ONE_PARAGRAPH_PROJECT_SUMMARY: 2-4 sentences. What the project does, what
problem it solves, and the key technologies/services involved. Name the
domain concepts a reader needs to know to follow the rest of the doc.}}

## Why {{PROJECT_NAME}}

{{MOTIVATION_AND_CONTEXT: Why does this project exist? What was the
previous state, what changed, and what does the new state enable? If this
is a greenfield project, describe the business or technical problem and
why the chosen approach was selected over alternatives.}}

## Architecture

```mermaid
graph LR
    {{COMPONENT_A}} -->|{{ACTION}}| {{COMPONENT_B}}
    {{COMPONENT_B}} --> {{DATASTORE_A}}
    {{COMPONENT_B}} --> {{DATASTORE_B}}
    {{COMPONENT_B}} -->|{{ACTION}}| {{COMPONENT_C}}
    {{COMPONENT_C}} --> {{EXTERNAL_SYSTEM}}
```

<!-- Replace the above with a top-level Mermaid diagram of the system.
     Goal: a reader sees the major components and how data flows between
     them in under 10 seconds. Keep <= ~10 nodes. -->

### Data Flow: {{PRIMARY_FLOW_NAME}}

```mermaid
sequenceDiagram
    participant {{ACTOR_1}}
    participant {{ACTOR_2}}
    participant {{ACTOR_3}}
    {{ACTOR_1}}->>{{ACTOR_2}}: {{STEP_DESCRIPTION}}
    {{ACTOR_2}}->>{{ACTOR_3}}: {{STEP_DESCRIPTION}}
    Note over {{ACTOR_2}}: {{INTERNAL_STEP}}
    {{ACTOR_2}}-->>{{ACTOR_1}}: {{RESPONSE}}
```

### Data Flow: {{SECONDARY_FLOW_NAME}}

<!-- Add additional sequence diagrams for each major flow (e.g., training,
     batch ingest, user signup). Delete this section if there is only one
     flow. -->

## {{DOMAIN_CONCEPT_TABLE_TITLE}}

<!-- Optional: include a table of domain concepts (segments, user roles,
     tenant types, etc.) that recur throughout the codebase. Delete this
     section if not applicable. -->

| {{COLUMN_1}} | {{COLUMN_2}} | {{COLUMN_3}} | {{COLUMN_4}} |
|--------------|--------------|--------------|--------------|
| {{VALUE}}    | {{VALUE}}    | {{VALUE}}    | {{VALUE}}    |
| {{VALUE}}    | {{VALUE}}    | {{VALUE}}    | {{VALUE}}    |

## Prerequisites

- {{PREREQ_1: e.g., AWS account with X, Y, Z permissions}}
- {{PREREQ_2: e.g., language version}}
- {{PREREQ_3: e.g., system tools — Docker, Terraform, etc.}}
- {{PREREQ_4: e.g., external accounts or credentials needed}}

## Setup

```bash
# Clone the repository
git clone {{REPO_URL}}

# Install dependencies
{{INSTALL_COMMAND}}

# Platform-specific setup (delete if not needed)
{{PLATFORM_SETUP_COMMAND}}

# Run tests
{{TEST_COMMAND}}

# {{OPTIONAL_BUILD_STEP_DESCRIPTION}}
{{BUILD_COMMAND}}
```

## Project Structure

```
{{ROOT_DIR}}/
  {{DIR_1}}/              {{DIR_1_PURPOSE}}
    {{FILE_OR_SUBDIR}}    {{PURPOSE}}
    {{FILE_OR_SUBDIR}}    {{PURPOSE}}
  {{DIR_2}}/              {{DIR_2_PURPOSE}}
    {{FILE_OR_SUBDIR}}    {{PURPOSE}}
  {{DIR_3}}/              {{DIR_3_PURPOSE}}
    {{FILE_OR_SUBDIR}}    {{PURPOSE}}
```

<!-- List the directories and primary files. Annotate each with a one-line
     purpose. Don't list every file — only the ones a new contributor needs
     to find quickly. -->

## Environment Variables

<!-- Delete this section if the project has no runtime config. -->

| Variable | Description | Example |
|----------|-------------|---------|
| `{{VAR_NAME}}` | {{WHAT_IT_CONTROLS}} | `{{EXAMPLE_VALUE}}` |
| `{{VAR_NAME}}` | {{WHAT_IT_CONTROLS}} | `{{EXAMPLE_VALUE}}` |
| `{{VAR_NAME}}` | {{WHAT_IT_CONTROLS}} | `{{EXAMPLE_VALUE}}` |

## {{STORAGE_OR_DATA_LAYOUT_TITLE}}

<!-- Optional: if the project uses object storage, a database, or a file
     system layout that contributors must know, document the structure
     here. Delete if not applicable. -->

```
{{STORAGE_ROOT}}/
  {{PATH_1}}/
    {{FILE_OR_SUBPATH}}
    {{FILE_OR_SUBPATH}}
  {{PATH_2}}/
    {{FILE_OR_SUBPATH}}
```

## Deployment

<!-- Briefly describe the deployment story. Link to the CI/CD config and
     the DEVOPS_HANDOFF.md for the full operational checklist. -->

{{DEPLOYMENT_OVERVIEW: 1-2 sentences about how deploys happen — CI/CD
trigger, manual gate, environments.}}

```bash
{{DEPLOYMENT_COMMAND_OR_PROCEDURE}}
```

For the full deployment checklist see [DEVOPS_HANDOFF.md](DEVOPS_HANDOFF.md).

## Rollback

{{ROLLBACK_SUMMARY: 1-2 sentences on how to roll back quickly. State the
expected time-to-rollback.}}

See [ROLLBACK.md](ROLLBACK.md) for the full procedure.

## Operations

See [RUNBOOK.md](RUNBOOK.md) for operational procedures including:
- {{OPERATION_1}}
- {{OPERATION_2}}
- {{OPERATION_3}}
- {{OPERATION_4}}
- {{OPERATION_5}}

## Architecture Deep Dive

See [ARCHITECTURE.md](ARCHITECTURE.md) for detailed component descriptions,
error handling, and observability design.

## Key Dependencies

| Package | Version | Purpose |
|---------|---------|---------|
| {{PKG}} | {{VER}} | {{WHY_IT_IS_USED}} |
| {{PKG}} | {{VER}} | {{WHY_IT_IS_USED}} |
| {{PKG}} | {{VER}} | {{WHY_IT_IS_USED}} |

<!-- List only load-bearing dependencies — the ones whose version
     matters or whose role isn't obvious from the name. Don't dump the
     entire lock file. -->
