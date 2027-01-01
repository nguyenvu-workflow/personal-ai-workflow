# Personal AI Workflow

Repository for designing and maintaining a personal product-development workflow supported by AI agents.

## Start here

1. [WORKFLOW_CONTEXT.md](./WORKFLOW_CONTEXT.md) — current state, approvals, open questions, and next action.
2. [WORKFLOW_MODEL.md](./WORKFLOW_MODEL.md) — conceptual model for Intake, Selection / Shaping, Execution, and Initiative / Task separation.
3. [DECISIONS.md](./DECISIONS.md) — append-only decision history and rationale.

## Working rules

- Conversation history is useful context, but the repository is the durable record of workflow state and design decisions.
- A proposal is not an approved decision. Silence or lack of objection is not approval.
- AI may analyze and recommend; the user retains final authority over product selection and consequential decisions.
- Prefer small, reviewable changes and do not add agents or automation without a practical need.

## Current scope

The immediate work is to design the minimum GitHub data model for Initiative and Task, including their relationship and the views needed to support the approved workflow. Agent orchestration and advanced automation come later.
