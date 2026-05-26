# md-reports-template

A reusable set of markdown templates for generating professional
documentation for any software project, paired with explicit
instructions for an AI agent to fill them in.

## What's in here

```
.
├── README.md              ← you are here
├── AI_INSTRUCTIONS.md     ← prompt-grade instructions for an AI agent
└── templates/
    ├── README.md          ← project-level README template
    ├── ARCHITECTURE.md    ← component-level deep dive template
    ├── DEVOPS_HANDOFF.md  ← deployment + cutover task list template
    ├── ROLLBACK.md        ← emergency rollback procedure template
    └── RUNBOOK.md         ← day-to-day operations template
```

Each template in `templates/` contains:

- `{{PLACEHOLDER}}` strings to be replaced with project-specific content.
- `<!-- guidance -->` HTML comments explaining what each section is for
  (stripped before publishing).
- A header comment block describing the template's purpose and how to
  use it (stripped before publishing).

## How to use this (humans)

1. Clone or copy `templates/` into your project's repo (typically at
   the repo root, or under `docs/`).
2. Open each file, replace every `{{PLACEHOLDER}}` with real content,
   and delete any sections that don't apply to your project.
3. Delete the `<!-- TEMPLATE: ... -->` header comment in each file.
4. Commit.

## How to use this (with an AI)

1. Point your AI agent (Claude Code, Cursor, GitHub Copilot Workspace,
   ChatGPT, Gemini, etc.) at the project you want to document.
2. Give it this repo as context — either by cloning it alongside the
   project, by linking to the raw files, or by pasting the contents.
3. Tell it:

   > Read `AI_INSTRUCTIONS.md` from the md-reports-template repo.
   > Then follow its process to generate the five documentation files
   > for **this** project.

4. The AI will discover the project, plan, generate, and verify the
   docs per the rules in `AI_INSTRUCTIONS.md`.

5. Review the AI's output. Fill in any **TBD** markers the AI flagged.
   Verify the assumptions it lists.

## Why these five documents

| Document | Audience | Answers |
|----------|----------|---------|
| `README.md` | Everyone landing on the repo | What is this? How do I run it? |
| `ARCHITECTURE.md` | New engineers, reviewers | How does it actually work? |
| `DEVOPS_HANDOFF.md` | Ops / SRE / platform team | What do I need to deploy this? |
| `ROLLBACK.md` | On-call at 2 AM | How do I make the bleeding stop? |
| `RUNBOOK.md` | Day-to-day operators | How do I run / debug this? |

These cover the four operational lifecycles of a service: **onboard**,
**deploy**, **operate**, **recover**. Together they get a project from
"works on my machine" to "the team can own it."

## Design principles

The templates are opinionated:

- **Diagrams over prose.** Every README and ARCHITECTURE template
  includes Mermaid scaffolds. Structure renders in seconds; paragraphs
  don't.
- **Tables over bullet lists** for anything with parallel structure
  (env vars, IAM roles, error → handler mappings, metric → meaning).
- **Commands are copy-pasteable.** No `<your-thing-here>` inline —
  use variables a reader can grep-replace.
- **Section ORDER is load-bearing.** Operators learn locations.
  Don't shuffle sections without reason.
- **An empty honest doc beats a populated lie.** Where data is
  unknown, mark it `TBD` rather than fabricating.

These principles are encoded as rules in `AI_INSTRUCTIONS.md` so an AI
agent follows them too.

## License

Use freely. Attribution welcome but not required.
