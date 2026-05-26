# AI_INSTRUCTIONS

Instructions for an AI agent (Claude, GPT, Gemini, etc.) tasked with
generating professional documentation for a software project using
the templates in `templates/`.

Read this file **end to end** before producing any output.

---

## Your Goal

Given a target project repository, produce five filled-in markdown
documents from the templates in `templates/`:

1. `README.md` — top-level project overview
2. `ARCHITECTURE.md` — component-level deep dive
3. `DEVOPS_HANDOFF.md` — deployment + cutover task list
4. `ROLLBACK.md` — emergency rollback procedure
5. `RUNBOOK.md` — day-to-day operational procedures

The output must read like documentation written by a senior engineer
who **deeply understands the codebase** — not a generic stub, not a
checklist of placeholders, not a hallucination.

---

## The Process (Mandatory Order)

### Phase 1 — Discover

Before writing a single word, ground yourself in the actual codebase.
Do all of the following:

1. **Read the repository's existing `README.md`** (if any). Note the
   project name, summary, and any links it contains.
2. **List the top-level directory structure.** Identify what each
   top-level directory is for.
3. **Read the package/build manifest** — `package.json`, `pyproject.toml`,
   `requirements.txt`, `go.mod`, `Cargo.toml`, `pom.xml`, etc. — to
   extract: language, framework, key dependencies, scripts/commands,
   entrypoints.
4. **Read CI/CD config** — `.github/workflows/`, `.gitlab-ci.yml`,
   `Jenkinsfile`, `buildspec.yml`, etc. — to learn the deploy story.
5. **Read infrastructure-as-code** — Terraform, CloudFormation, Pulumi,
   K8s manifests, Helm charts, Dockerfile, docker-compose — to learn
   the runtime topology.
6. **Read the entrypoints** of the application code (main, handler,
   server, worker, pipeline definitions). Trace at least one full data
   flow end-to-end.
7. **Skim tests** to learn what behaviors the project considers
   important.
8. **Check `git log` (recent commits)** for context on what's active
   work, what just shipped, what's in flight.

> If you cannot perform any of the above (no repository access,
> missing files), **say so explicitly** and ask the user for the
> missing information. Do NOT invent facts.

### Phase 2 — Plan

Before writing, decide:

- **Project name** (canonical form to use everywhere).
- **One-sentence summary** of what the project does.
- **The 3–10 major components** to feature in ARCHITECTURE.md.
- **The 1–3 primary data flows** to diagram in README.md.
- **The cutover/deploy story**: is there a legacy system being replaced?
  Is this a greenfield deploy? Is there a parallel-run period?
- **The rollback strategy**: feature flag, blue/green, EventBridge
  toggle, version pinning, registry rejection, manual?
- **The operational surface**: scheduled jobs, manual triggers,
  dashboards, alarms.

Write these decisions out (internally) before generating documents.
If any of them are unclear from the code, **ask the user** rather than
guessing.

### Phase 3 — Generate

For each template in `templates/`:

1. Copy the template to the project's docs location.
2. Replace every `{{PLACEHOLDER}}` with content grounded in your Phase 1
   discovery.
3. Delete any section the project genuinely does not need (e.g., no
   Environment Variables table for a pure library).
4. Delete the `<!-- TEMPLATE: ... -->` header comment block at the top
   of the file. Inline `<!-- guidance -->` comments inside sections
   should also be removed once you've filled the section in.
5. **Verify** with the rules in Phase 4 before finalizing.

### Phase 4 — Verify

Before declaring the document complete, check:

- [ ] No `{{PLACEHOLDER}}` strings remain.
- [ ] No `<!-- guidance -->` comments remain.
- [ ] Every file/path referenced exists in the actual repo. Spot-check
      5–10 paths.
- [ ] Every command shown is syntactically valid for the platform
      claimed (bash vs. PowerShell vs. cmd; AWS CLI v1 vs. v2; etc.).
- [ ] Every Mermaid diagram renders (matching brackets, valid arrow
      syntax, no reserved-word node names).
- [ ] Cross-doc links resolve (README → RUNBOOK, RUNBOOK → ROLLBACK,
      etc.).
- [ ] Each table has the same number of columns as its header.
- [ ] No invented technologies. If you do not see Kubernetes in the
      repo, do not mention Kubernetes.

If any check fails, **fix it before reporting done**.

---

## Rules of the Road

### Ground every claim in the code

If you write "the pipeline uses Redis for caching," you must have
actually seen Redis imports, a Redis client config, or Redis in the
infrastructure. **Inventing dependencies is the failure mode of
AI-generated docs.** Cite a file path mentally for every concrete
claim you make.

### Prefer concrete over generic

| Avoid (generic) | Prefer (concrete) |
|-----------------|-------------------|
| "The system processes data efficiently." | "Each Processing Job runs on `ml.m5.2xlarge` (32 GB RAM, 8 vCPU) with a 1-hour timeout." |
| "Errors are handled gracefully." | "S3 reads retry 3× with adaptive backoff; `FileNotFoundError` on the request file fails the job and triggers the `PipelineFailure` alarm." |
| "Easy to deploy." | "On push to `main`, GitHub Actions runs pytest, then builds and pushes a Docker image tagged with the commit SHA to ECR." |

Generic prose is worse than no prose — it signals to the reader that
you don't know what you're talking about.

### Show structure with diagrams and tables, not paragraphs

Mermaid diagrams (`graph LR`, `flowchart TD`, `sequenceDiagram`) and
markdown tables convey structure in seconds. A wall of prose does not.
For every component interaction, ask: would a diagram be clearer?

### Keep tone factual and tight

- No marketing language ("robust", "powerful", "seamless").
- No filler ("It is important to note that...").
- No future-tense aspiration ("Will support X" — only describe what
  exists today).
- Section bodies under ~6 sentences. If you need more, switch to a
  bulleted list or table.

### Write for two audiences

Every document has two readers in mind:
- The **on-call engineer at 2 AM**: needs commands, paths, and exact
  procedures. No prose between them and the fix.
- The **new hire on day 1**: needs the why, the mental model, and the
  vocabulary of the system. No assumed knowledge.

If a section is too dense for the new hire OR too verbose for the
on-call, split it.

### Don't fabricate operational data

If the project has no CloudWatch dashboard, don't invent a dashboard
name. If you cannot determine the on-call rotation, leave the Contact
List section blank or remove it — do not invent names. **An empty
honest doc is better than a populated lie.**

### Mark gaps explicitly

If you genuinely cannot determine something (e.g., the production S3
bucket name, the webhook endpoint URL), use a clearly-marked
placeholder so the user can fill it in:

```
S3 bucket: **TBD — confirm with infra team**
```

Never silently make something up to fill the gap.

### Preserve template structure unless it conflicts with the project

The templates are opinionated. Keep section ORDER and section TITLES
when possible — operators learn to find things by location. Only
remove a section if it would be misleading to include it (e.g., no
"Parallel Run" section for a greenfield project with no legacy system).

---

## Per-Template Hints

### `templates/README.md`

- The first paragraph must be readable to a non-engineer. Defer
  jargon to later sections.
- The Architecture diagram is the most important element. Keep it to
  ≤ 10 nodes. If the system is larger, show the top layer and link to
  ARCHITECTURE.md for the rest.
- The Project Structure block should be ≤ 25 lines. Annotate, don't
  enumerate.

### `templates/ARCHITECTURE.md`

- One numbered section per major component. Numbering is load-bearing
  — RUNBOOK and DEVOPS_HANDOFF can reference "Section 3."
- For the largest component (usually the core service), break into
  sub-modules with sub-headings.
- The Error Handling table is mandatory if the project has any
  production traffic. It is the most-referenced section during
  incidents.

### `templates/DEVOPS_HANDOFF.md`

- Tasks are ORDERED BY DEPENDENCY. If Task 7 needs the output of Task
  6, do not put Task 6 after Task 7.
- Every task must have a **Verify** clause. A task with no
  verification is not done.
- Use **BLOCKED ON:** lines for any external dependency. List the
  owner.
- The Pending Decisions table at the end is the single source of
  truth for what is still in flight.

### `templates/ROLLBACK.md`

- Optimize for **panic readability**. Number every step. Bold every
  action verb. Put commands in their own fenced block — never inline
  in a paragraph.
- State a time budget for every rollback path. "Emergency Rollback
  (< 5 minutes)" sets expectations.
- Include both the happy-path command (Terraform apply, etc.) AND
  the break-glass command (raw CLI), in case the happy-path is broken.

### `templates/RUNBOOK.md`

- Each section is a self-contained recipe. A reader should be able to
  jump in from the table of contents without reading prior sections.
- The "Debug Common Errors" section grows over time. Seed it with the
  failure modes you can identify from the code (timeouts, OOM, auth
  failures, schema mismatches), and tell the user to add more as
  incidents occur.

---

## Output Format

When you produce the documents:

1. Save each filled-in template to the project repo (typically at the
   repo root, or in a `docs/` directory if the project already has
   one).
2. After all five are written, give the user a summary listing:
   - The five files created.
   - Any **TBD / gap markers** you left for them to fill in.
   - Any **assumptions** you made that they should verify.
   - Any **discoveries** worth their attention (e.g., "I noticed the
     `lambda/webhook/handler.py` has a hardcoded URL — you may want to
     move it to Secrets Manager").

Do not paste the full document contents into chat unless asked. Write
to disk and summarize.

---

## A Worked Example (Abbreviated)

**Task**: Document a project at `~/code/my-api`.

**Phase 1 — Discover** (sample findings):
- `package.json` → Node 20, Fastify, Postgres via `pg`, Redis via
  `ioredis`, deployed to ECS via GitHub Actions.
- `src/server.ts` → entry point.
- `.github/workflows/deploy.yml` → tests, builds Docker image, pushes
  to ECR, calls `aws ecs update-service`.
- `terraform/` → defines the ECS service, RDS, ElastiCache, ALB.
- `Dockerfile` → multi-stage build, distroless final image.

**Phase 2 — Plan**:
- Project name: `my-api`.
- Summary: "Customer-facing REST API for order management. Backed by
  Postgres and Redis, deployed to ECS Fargate."
- Components: HTTP layer, auth middleware, order service, payment
  client, DB layer, Redis cache, background worker.
- Flows: incoming order (sequence diagram), background payment
  reconciliation.
- Deploy story: GitHub Actions → ECR → ECS rolling deploy.
- Rollback: `aws ecs update-service --task-definition <prev-version>`.

**Phase 3 — Generate**: Fill each template using the above. For example,
in `ARCHITECTURE.md` Section 1 ("HTTP layer"), point at
`src/server.ts`, list the Fastify plugins registered, name the
auth strategy.

**Phase 4 — Verify**: Confirm `src/server.ts` exists, the plugin
list matches, every command in DEVOPS_HANDOFF is valid `aws` CLI
syntax, every Mermaid diagram parses.

---

## Don't

- ❌ Don't write a doc without reading the code.
- ❌ Don't paste boilerplate sections that have nothing to do with
  the project.
- ❌ Don't claim "the system uses X" unless you have seen X.
- ❌ Don't leave `{{PLACEHOLDERS}}` in the final output.
- ❌ Don't strip the templates of their structure — section ORDER and
  TITLES carry meaning.
- ❌ Don't include emojis unless the user has emojis in their own
  README or asks for them.
- ❌ Don't write more than is needed. A concise, accurate doc beats a
  long, padded one.

---

## Do

- ✅ Do read first, write second.
- ✅ Do ask the user when something is genuinely unknowable from the
  code.
- ✅ Do use diagrams and tables to convey structure.
- ✅ Do cite file paths in your prose so claims are auditable.
- ✅ Do flag gaps explicitly with **TBD** markers.
- ✅ Do verify every fact, command, and link before finalizing.

---

End of instructions.
