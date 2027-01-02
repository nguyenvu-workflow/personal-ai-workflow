# Personal AI Workflow

Repository for designing and maintaining a personal product-development workflow supported by AI agents.

## Start here

Read these two core documents in order:

1. [WORKFLOW_CONTEXT.md](./WORKFLOW_CONTEXT.md) — original goal, current state, accepted workflow, operating rules, open questions, and active work reference.
2. [DECISIONS.md](./DECISIONS.md) — decision history, rationale, alternatives, consequences, and explicit status.

This README is the entry point, not a separate continuity record.

## Starting a new AI work session

- Inspect the latest commit on `main` and the current repository state before relying on prior chat context.
- Read `WORKFLOW_CONTEXT.md` and `DECISIONS.md`.
- Check relevant Issues / PRs and identify the current active work.
- If repository access is unavailable, do not guess or treat remembered content as current. Ask the user for access or the latest documents.
- Silence, lack of objection, or merging a PR alone does not constitute approval.

## Working rules

- The repository is the durable source of workflow state and decision rationale.
- AI may analyze and recommend; the user retains final authority over product selection and consequential decisions.
- Record material decisions immediately when the user explicitly approves or rejects them (D-010); perform the broader continuity update at session end (D-009).
- Prefer small, reviewable changes. Do not add agents or automation without a practical need.

## Current scope

The immediate work is to design the minimum GitHub data model for Initiative and Task, including their relationship and the views needed to support Intake, Selection / Shaping, and Kanban Execution. Agent orchestration and advanced automation come later.
