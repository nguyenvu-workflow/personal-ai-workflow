# Decision Log

> **Document status:** Active decision record  
> **Version:** 0.2  
> **Last updated:** 2027-01-01  
> **Maintenance rule:** Append new records. Do not silently edit history or erase superseded decisions.

## 1. Purpose and rules

This file preserves the reasoning behind important workflow and architecture choices.

A future conversation or AI agent must not assume that a proposal was accepted merely because it appears in this file. Every record has a status.

### Status meanings

- **Approved:** explicitly accepted by the user.
- **Proposed:** suggested, but not explicitly accepted.
- **Recorded baseline:** carried forward from the project handoff; preserve as context, but do not misrepresent it as a new approval.
- **Rejected:** explicitly declined.
- **Superseded:** replaced by a later decision. Keep the old record and link the replacement.

When changing an approved decision, add a new record that explains what changed, why, and which earlier record it supersedes.

For every material decision, record context, decision or proposal, rationale, alternatives actually discussed, consequences, review conditions, status, and source. Do not invent alternatives, evidence, or reasons.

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
**Source:** Explicit user confirmation in the conversation  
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
**Source:** Proposed in the conversation; user said they had no opinion  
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

**Status:** Proposed in the initial record; operational use adopted by D-009  
**Source:** User identified cross-conversation context loss; assistant proposed the structure  
**Date:** 2027-01-01

### Context
The workflow will be designed across many conversations. Relying on chat history alone risks losing current intent, progress, and decision rationale.

### Initial proposal
Maintain:
- `WORKFLOW_CONTEXT.md` — current state, accepted workflow, open questions, and next action.
- `DECISIONS.md` — append-only decision history and design rationale.

Use the repository README as an entry point. Keep GitHub Issues / Projects as the operational task system once configured.

### Rationale
A current-state snapshot answers “where are we now?” while the decision log answers “why did we choose this?”

### Consequences
The two-file convention is now in operational use as recorded in D-009. Additional model documentation may be added when it serves a distinct purpose.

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

---

## D-007 — Combine GTD-inspired Intake, Shape Up-inspired Shaping, and Kanban Execution

**Status:** Approved  
**Source:** User explicitly agreed to the proposed combined workflow  
**Date:** 2027-01-01

### Context
A single framework does not cover all needs of a personal AI-assisted product workflow. Intake, deciding what merits investment, shaping work before implementation, and managing execution are distinct problems.

### Decision
Use a tailored combination:
- **GTD-inspired Intake:** capture incoming ideas and work, then clarify and classify them.
- **Shape Up-inspired Selection & Shaping:** understand the problem, desired outcome, scope, effort appetite, assumptions, and risks before committing to implementation.
- **Kanban Execution:** visualize work, manage flow, and limit excessive parallel work.
- **Human-driven decisions:** AI analyzes and recommends; the user makes the final decision about what to select and start.

### Rationale
The combination assigns each approach to the problem it addresses best without requiring a heavyweight end-to-end methodology.

### Alternatives and exclusions discussed
- Scrum and its sprint-oriented ceremonies were not selected for the initial stage.
- Shape Up's original six-week cycle and full team-oriented process were not selected.
- RICE scoring was considered but deferred because reliable reach, impact, confidence, and effort inputs are not yet available.

### Consequences
This is an adapted system, not a claim that the combined method is a recognized standard framework. Keep implementation lightweight and review it through actual use.

### Review conditions
Review when real project experience shows that intake, selection, shaping, or execution is becoming difficult to manage.

---

## D-008 — Separate Initiative from executable Task

**Status:** Approved  
**Source:** User explicitly agreed to the proposed distinction  
**Date:** 2027-01-01

### Context
Putting product ideas and small implementation activities into one undifferentiated task list risks creating detailed technical work before deciding whether an idea is worth pursuing.

### Decision
Maintain two conceptual levels:
- **Initiative:** a product idea, problem, opportunity, or larger outcome that needs evaluation and shaping.
- **Task:** a concrete, executable unit of work that can be assigned, implemented, and checked.

An Initiative may produce multiple Tasks after it is selected and shaped. The planning entity is called Initiative to avoid confusing it with the GitHub Projects product feature.

### Consequences
The approved task lifecycle applies to executable Tasks. The Initiative lifecycle, GitHub representation, and linking mechanism remain open and must be designed before configuring GitHub Projects.

### Review conditions
Review if the distinction creates unnecessary administration or fails to represent actual product work.

---

## D-009 — Adopt the repository continuity practice for cross-conversation work

**Status:** Approved  
**Source:** User instructed that progress be updated on GitHub and asked for handoff text to exclude information recoverable by reading the repository  
**Date:** 2027-01-01

### Context
The system is developed across multiple conversations. The user wants the next conversation to continue without duplicating information already preserved in GitHub.

### Decision
Use the repository as the durable source for current workflow context, model documentation, and decision rationale. At session start, read the current repository documents. At session end, update them through the repository's normal reviewable change process.

### Rationale
This avoids maintaining a second, conflicting copy of detailed workflow decisions in handoff prompts.

### Consequences
Handoff text should focus on conversation-specific continuity, user interaction preferences, unresolved points not yet recorded, and the immediate instruction to inspect the repository. It should not reproduce the repository's project goals, accepted workflow, or detailed design decisions.

### Review conditions
Review if the repository ceases to be accessible or no longer provides a reliable record.
