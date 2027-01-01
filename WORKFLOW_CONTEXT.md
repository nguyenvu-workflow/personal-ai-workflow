# Workflow Context

> **Document status:** Draft for review  
> **Version:** 0.1  
> **Last updated:** 2027-01-01  
> **Purpose:** Preserve the current state and design intent so work can continue across separate conversations and AI models.

## 1. How to use this document

At the beginning of a new work session, read this file and [DECISIONS.md](./DECISIONS.md) before proposing changes.

At the end of a work session:
1. Update the current status and next action.
2. Record newly accepted decisions in `DECISIONS.md`.
3. Keep proposals, accepted decisions, rejected options, and unresolved questions separate.
4. Do not rewrite history to make an earlier decision appear different.

This document is a compact current-state snapshot, not a transcript of every conversation.

## 2. Overall purpose

Build a personal, AI-assisted system for developing and operating small independent products. The system should reduce repetitive project-management work, preserve project state between sessions, and allow suitable tasks to be delegated to agents with explicit role and permission boundaries.

The user retains authority over product scope, important architecture, quality, security, release, and financial decisions.

The initial activity is an independent hobby with possible income potential. It is not assumed to be a startup or a large product effort.

## 3. Product and technology direction

The handoff document records the following strategic direction:

- First priority: niche Mini Web Apps / professional tools, with the possibility of evolving into Micro-SaaS when real demand is demonstrated.
- Other areas to consider: developer tools, browser extensions, desktop utilities, engineering utilities, mobile apps, and games.
- Prefer small, finishable products that can be built and released independently.
- Start with simple web technologies where sufficient: HTML, CSS, JavaScript, and Vite. Add frameworks, backend services, databases, game engines, PWA, or Capacitor only when a product needs them.
- GitHub is the intended center for source code, issues, project tracking, documentation, and automation.

These are recorded project baselines from the handoff. They are not quantitative claims about which product category is most profitable.

### Important constraints

- Do not use company-owned source code, PDKs, netlists, design data, or confidential documents in personal projects or AI-agent context.
- Do not describe educational EDA-inspired utilities as production-accurate EDA tools unless they have been properly validated.
- Prefer least privilege, explicit scopes, reviewable changes, and controlled spending.
- Do not add agents, frameworks, or automation without a practical need.

## 4. Workflow status

### 4.1 Task lifecycle — approved

The user explicitly approved this first task workflow:

| Status | Meaning |
|---|---|
| Backlog | Captured, but not yet ready to execute |
| Ready | Objective, scope, and completion criteria are sufficiently clear |
| In Progress | Work is being carried out |
| Review / Testing | The result is checked against its acceptance criteria |
| Done | The acceptance criteria have been checked and met |
| Blocked | Exceptional status for work that cannot continue because of a blocker or dependency |

Blocked is an exception state, not another normal completion stage.

Operational rule: when a work session on a task ends, record its current status, work completed, remaining problems or blockers, and a concrete Next Action.

A task is not Done merely because its implementation agent reports completion. It must be checked against its acceptance criteria.

### 4.2 Task template — proposed, not approved

The proposed minimum GitHub Issue structure is:

- Objective
- Scope
- Acceptance Criteria
- Dependencies
- Next Action

Task ID is supplied by GitHub. Status belongs in GitHub Projects rather than being duplicated in the Issue description. Owner / Agent can be managed through GitHub assignment or project fields.

The user has not explicitly approved this template yet. Do not treat it as final.

### 4.3 Project-management platform

GitHub is the selected central platform in the project handoff.

Intended responsibilities:
- Repository: source code and durable project documentation.
- GitHub Issues: task descriptions, scope, acceptance criteria, dependencies, and next action.
- GitHub Projects: task status and project-level views.
- GitHub Actions: CI and automation when needed.

The detailed Projects configuration, fields, views, labels, and backlog prioritization rules have not yet been designed.

## 5. Documentation and continuity approach

The current proposal is to use two primary documents:

- `WORKFLOW_CONTEXT.md`: current state, accepted workflow, open questions, and next action.
- `DECISIONS.md`: append-only history of design decisions and their rationale.

The repository README serves as a short entry point.

The intended source-of-truth rule is:
- Use GitHub Issues / Projects for operational task state once configured.
- Use `WORKFLOW_CONTEXT.md` for the current overall system state.
- Use `DECISIONS.md` for the history and rationale of decisions.
- Do not rely on chat history as the only place where an important decision exists.

This document structure and update procedure are included as a proposal in this initial change. They become the adopted repository convention after the user reviews and accepts the change.

## 6. Agent architecture direction

The handoff identifies these eventual roles:

- Project Manager
- Research / Product
- Developer
- QA / Tester
- Release
- Communication / Marketing
- Independent Risk & Security Agent (IRSA)

Do not implement all roles at once. The initial operational set proposed in the handoff is Project Manager, Developer, and QA. The detailed orchestration design remains open.

### IRSA principles recorded in the handoff

IRSA is intended to be independent of operational agents. It assesses proposed actions but does not execute them or modify source code. A separate policy-enforcement component applies deterministic rules; higher-risk actions require human approval. Operational agents must not have an alternate direct path that bypasses the Action Gateway.

The Action Gateway, risk schema, policy rules, authentication, approval interface, execution service, and audit-log implementation have not yet been designed.

## 7. Current status snapshot

| Area | Status | Notes |
|---|---|---|
| Task lifecycle v1.0 | Approved | User explicitly agreed to the six statuses and their basic meanings |
| Task template v1.0 | Proposed | Structure drafted; not explicitly approved |
| Documentation & continuity files | Draft for review | This PR introduces the initial structure |
| Backlog management in GitHub Projects | Not started | Next workflow-design topic after continuity conventions are accepted |
| Agent orchestration | Not started | Do not select a framework yet |
| Independent Risk & Security implementation | Not started | Preserve the principles above; implementation remains open |
| First product | Not decided | No specific product selected |

## 8. Open questions

Do not silently decide these items:

1. Final approval and detailed rules for the Task Template.
2. GitHub Projects fields, views, labels, and backlog-prioritization method.
3. How dependencies and blocked tasks should be represented in practice.
4. How to define and select the next task.
5. AI provider / model and agent orchestration approach.
6. Action Gateway API, authentication, and action schema.
7. Policy Engine rules and R0–R3 thresholds.
8. Human-approval interface and audit-log implementation.
9. Communication integrations, backend, database, payment provider, and production hosting.
10. Actual budget and first product.

## 9. Next action

**Immediate next action:** Review this documentation structure and the proposed Task Template. Once the continuity convention is accepted, continue with the next workflow-design topic: GitHub Projects backlog management.

Before making any substantive workflow change, inspect the relevant rationale in `DECISIONS.md` and identify which existing goals or constraints the change could affect.

## 10. Update log

| Date | Change |
|---|---|
| 2027-01-01 | Initial context snapshot created from the project handoff and decisions made in the current conversation. |
