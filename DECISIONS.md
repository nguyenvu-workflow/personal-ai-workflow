# Decision Log

> **Document status:** Draft for review  
> **Version:** 0.1  
> **Last updated:** 2027-01-01  
> **Maintenance rule:** Append new records. Do not silently edit history or erase superseded decisions.

## 1. Purpose and rules

This file preserves the reasoning behind important workflow and architecture choices.

A future conversation or AI agent must not assume that a proposal was accepted merely because it appears in this file. Every record has a status.

### Status meanings

- **Approved:** explicitly accepted by the user.
- **Proposed:** suggested, but not explicitly accepted.
- **Recorded baseline:** carried forward from the project handoff; preserve as context, but do not misrepresent it as a new approval in this conversation.
- **Rejected:** explicitly declined.
- **Superseded:** replaced by a later decision. Keep the old record and link the replacement.

When changing an approved decision, add a new record that explains what changed, why, and which earlier record it supersedes.

For every material decision, record:
- Context / problem
- Decision or proposal
- Rationale
- Alternatives considered (only those actually discussed)
- Consequences and constraints
- Conditions that could justify review
- Status and source

Do not invent alternatives, evidence, or reasons that were not discussed. State when information is unknown.

---

## D-001 — Prioritize small, independent products, initially niche web tools

**Status:** Recorded baseline  
**Source:** Project handoff, sections 1–2  
**Date recorded:** 2027-01-01

### Context
The project is intended to begin as a personal Vibe Coding activity, with possible income potential. The user does not want to start by building a large startup or product.

### Direction recorded
Prioritize niche Mini Web Apps / professional tools, with a possible evolution to Micro-SaaS when real demand exists. Keep other product categories available for consideration.

### Rationale recorded in the handoff
Small products can have a clearer problem scope, can be developed and released independently, and may support different monetization approaches.

### Constraints
This is a strategic direction, not statistical proof that mini web apps are always more profitable than mobile apps or games.

### Review conditions
Review when actual user demand, project experience, time cost, or monetization evidence points to a different product direction.

---

## D-002 — Use GitHub as the central project-management platform

**Status:** Recorded baseline  
**Source:** Project handoff, sections 4 and 9  
**Date recorded:** 2027-01-01

### Context
The workflow needs a durable place for source code, task state, project documentation, and automation.

### Direction recorded
Use GitHub as the central platform:
- Repositories for code and durable documentation.
- Issues for work items.
- Projects for task status and project-level tracking.
- Actions for CI and automation when useful.

### Rationale recorded in the handoff
Avoid spreading project management across too many applications. Keep task state and source history close to the project.

### Consequences
The detailed GitHub Projects configuration is still open. Do not assume fields, views, labels, or automation have already been selected.

---

## D-003 — Adopt the first task lifecycle

**Status:** Approved  
**Source:** Explicit user confirmation in the current conversation  
**Date:** 2027-01-01

### Context
A simple task lifecycle is needed before designing the rest of the project workflow.

### Decision
Use these statuses:
1. Backlog
2. Ready
3. In Progress
4. Review / Testing
5. Done
6. Blocked

Blocked is an exceptional state used when work cannot continue because of a blocker or dependency.

### Rationale
The lifecycle provides a small, understandable view of whether work has been captured, prepared, started, checked, completed, or blocked.

### Operating rule
At the end of a work session, update status, completed work, remaining issues / blockers, and a concrete Next Action. A task is Done only after its acceptance criteria have been checked.

### Review conditions
Review if the lifecycle causes recurring ambiguity, hides important work states, or becomes difficult to use in practice.

---

## D-004 — Use a five-part minimum task template

**Status:** Proposed — not approved  
**Source:** Proposed in the current conversation; user said they had no opinion  
**Date:** 2027-01-01

### Context
Tasks need a consistent description so a person or agent can understand the expected result and the next step.

### Proposal
Use these sections in a GitHub Issue:
- Objective
- Scope
- Acceptance Criteria
- Dependencies
- Next Action

GitHub supplies the issue ID. Status should be managed in GitHub Projects rather than duplicated in the Issue description.

### Rationale
The sections describe the goal, boundaries, completion test, prerequisites, and next concrete action without making every task description excessively large.

### Alternatives considered
No other task-template alternatives were explicitly evaluated in the conversation.

### Open point
The user has not explicitly approved this template. Keep it Proposed until directly accepted or revised.

---

## D-005 — Establish a two-document continuity system

**Status:** Proposed — submitted for review in this PR  
**Source:** User identified cross-conversation context loss; assistant proposed the structure  
**Date:** 2027-01-01

### Context
The workflow will be designed across many conversations. Relying on chat history alone risks losing current progress, original intent, and the reasons behind earlier design choices.

### Proposal
Maintain two primary documents:
- `WORKFLOW_CONTEXT.md` — current state, accepted workflow, open questions, and next action.
- `DECISIONS.md` — append-only decision history and design rationale.

Use the repository README as an entry point. Keep GitHub Issues / Projects as the operational task system once configured.

### Rationale
A current-state snapshot answers “where are we now?” while the decision log answers “why did we choose this?” Separating these purposes makes updates easier to review and reduces the risk of losing design intent.

### Consequences
- At the start of a new conversation, read both documents.
- At the end of a work session, update current state and append any newly accepted decisions.
- Proposals, approved decisions, rejected options, and unresolved questions must remain distinguishable.
- Do not treat lack of objection as approval.
- Keep the documents concise; do not turn them into transcripts.

### Alternatives considered
No other documentation tools or architectures were explicitly compared in the conversation.

### Review conditions
Review if the documents become repetitive, difficult to maintain, or no longer provide a reliable current-state and rationale record.

---

## D-006 — Preserve an independent safety-control layer for agent actions

**Status:** Recorded baseline  
**Source:** Project handoff, section 7  
**Date recorded:** 2027-01-01

### Context
Operational agents may request actions that affect code, data, external users, production systems, permissions, or money.

### Direction recorded
The handoff proposes a separate Independent Risk & Security Agent (IRSA), an Action Gateway, a Policy Enforcement Engine, human approval for higher-risk actions, an Execution Service, and an independent audit log.

IRSA assesses actions but does not execute them. Policy enforcement must not depend on an LLM alone. Operational agents must not be able to bypass the Gateway through alternate direct access.

### Rationale recorded in the handoff
Separating assessment, policy enforcement, approval, and execution limits the ability of an operational agent to both initiate and authorize a risky action.

### Open point
This is an architectural direction, not an implemented or validated security guarantee. Threat modeling, permissions, authentication, policy details, and implementation remain to be designed and tested.
