# Workflow Context

> **Document status:** Active working context  
> **Version:** 0.2  
> **Last updated:** 2027-01-01  
> **Purpose:** Preserve the current system state and design intent across separate conversations and AI models.

## 1. How to use this document

At the beginning of a new work session, read this file, [WORKFLOW_MODEL.md](./WORKFLOW_MODEL.md), and [DECISIONS.md](./DECISIONS.md) before proposing changes.

At the end of a work session:
1. Update the current status and next action.
2. Append newly accepted decisions to `DECISIONS.md`.
3. Keep approved decisions, proposals, rejected options, and unresolved questions separate.
4. Do not rewrite decision history to make an earlier decision appear different.

This is a current-state snapshot, not a transcript of every conversation.

## 2. Overall purpose

Build a personal, AI-assisted system for developing and operating small independent products. The system should reduce repetitive project-management work, preserve state between sessions, and delegate suitable tasks to agents with explicit role and permission boundaries.

The user retains authority over product scope, important architecture, quality, security, release, and financial decisions.

The initial activity is an independent hobby with possible income potential. It is not assumed to be a startup or a large product effort.

## 3. Product and technology direction

The project baseline is:
- First priority: niche Mini Web Apps / professional tools, with the possibility of evolving into Micro-SaaS when real demand is demonstrated.
- Other areas remain possible: developer tools, browser extensions, desktop utilities, engineering utilities, mobile apps, and games.
- Prefer small, finishable products that can be built and released independently.
- Start with HTML, CSS, JavaScript, and Vite where sufficient. Add frameworks, backend services, databases, game engines, PWA, or Capacitor only when needed.
- GitHub is the central platform for source code, operational task tracking, documentation, and automation when useful.

These are project baselines, not quantitative claims about which product category is most profitable.

### Important constraints

- Do not use company-owned source code, PDKs, netlists, design data, or confidential documents in personal projects or AI-agent context.
- Do not describe educational EDA-inspired utilities as production-accurate EDA tools unless properly validated.
- Prefer least privilege, explicit scopes, reviewable changes, and controlled spending.
- Do not add agents, frameworks, or automation without a practical need.

## 4. Workflow status

### 4.1 Task lifecycle — approved

The user explicitly approved this first task lifecycle:

| Status | Meaning |
|---|---|
| Backlog | Captured, but not yet ready to execute |
| Ready | Objective, scope, and completion criteria are sufficiently clear |
| In Progress | Work is being carried out |
| Review / Testing | The result is checked against its acceptance criteria |
| Done | The acceptance criteria have been checked and met |
| Blocked | Exceptional state for work that cannot continue because of a blocker or dependency |

Blocked is an exception state, not another normal completion stage.

At the end of a work session on a task, record its current status, completed work, remaining issues or blockers, and a concrete Next Action. A task is not Done merely because an implementation agent reports completion; it must be checked against its acceptance criteria.

### 4.2 Task template — proposed, not approved

The proposed minimum GitHub Issue structure is:
- Objective
- Scope
- Acceptance Criteria
- Dependencies
- Next Action

GitHub supplies the Issue ID. Status belongs in GitHub Projects rather than being duplicated in the Issue description. Owner / Agent can be managed through GitHub assignment or project fields.

The user has not explicitly approved this template. Do not treat it as final.

### 4.3 Overall workflow model — approved direction

The user approved a combined, adapted approach:
- **GTD-inspired Intake:** capture incoming ideas and work, then clarify and classify them.
- **Shape Up-inspired Selection & Shaping:** analyze the problem, intended outcome, scope, effort appetite, assumptions, and risks before committing to implementation.
- **Kanban Execution:** make work visible, manage its flow, and avoid excessive parallel work.
- **Human-driven decision making:** AI analyzes and recommends; the user makes the final decision about what to select and start.

This is a tailored combination of selected practices, not an implementation of any one framework in full. In particular, do not impose Scrum ceremonies or Shape Up's original six-week cycle.

### 4.4 Initiative and Task — separate conceptual levels

Manage two distinct levels:
- **Initiative:** a product idea, problem, opportunity, or larger outcome that needs evaluation and shaping. Example: build a mini web app for a defined user problem.
- **Task:** a concrete, executable unit of work that can be assigned, implemented, and checked. Example: implement a specific input-validation function.

An Initiative may produce multiple Tasks after it is selected and shaped. Do not automatically turn every new idea into a set of implementation Issues.

The approved task lifecycle applies to executable Tasks. Initiative states, GitHub representation, and the exact relationship between Initiatives and Tasks have not yet been designed.

Use the term **Initiative** for the planning entity to avoid confusion with the GitHub Projects product feature.

### 4.5 Initial selection and flow controls

The initial operating direction is:
- Priority remains simple: High / Medium / Low.
- Priority informs selection but does not automatically start work.
- The AI analyzes the backlog and recommends a next Initiative or Task; the user decides.
- Trial a WIP limit of one main active Task at a time, then review it through actual use.
- Do not introduce RICE scoring until there is sufficiently credible product or user data to make its inputs meaningful.
- Do not introduce sprints or a fixed Shape Up cycle at this stage.

Definitions and exact decision criteria for each priority level still need to be designed.

## 5. Platform and operational source of truth

GitHub is the selected central platform.

Intended responsibilities:
- Repository: source code and durable system documentation.
- GitHub Issues: executable Task descriptions and acceptance criteria.
- GitHub Projects: operational status and useful task / initiative views, once configured.
- GitHub Actions: CI and automation when needed.

The exact Projects fields, views, labels, Initiative representation, and links between Initiative and Task are not yet configured or approved.

## 6. Documentation and continuity

Use these repository documents:
- `WORKFLOW_CONTEXT.md`: current system state, accepted workflow, open questions, and next action.
- `WORKFLOW_MODEL.md`: the current conceptual workflow and operating rules.
- `DECISIONS.md`: append-only history of decisions and their rationale.
- `README.md`: repository entry point.

At the start of a new session, read the context, model, and decision log. At the end, update the current state and append accepted decisions. Do not rely on chat history as the only record of an important decision.

## 7. Agent architecture direction

The eventual roles identified in the project handoff are:
- Project Manager
- Research / Product
- Developer
- QA / Tester
- Release
- Communication / Marketing
- Independent Risk & Security Agent (IRSA)

Do not implement all roles at once. The initial operational set proposed in the handoff is Project Manager, Developer, and QA. Detailed orchestration remains open.

### IRSA principles recorded in the handoff

IRSA is intended to be independent of operational agents. It assesses proposed actions but does not execute them or modify source code. A separate policy-enforcement component applies deterministic rules; higher-risk actions require human approval. Operational agents must not have an alternate direct path that bypasses the Action Gateway.

The Action Gateway, risk schema, policy rules, authentication, approval interface, execution service, and audit-log implementation have not yet been designed. These principles are an architectural direction, not an implemented or validated security guarantee.

## 8. Current status snapshot

| Area | Status | Notes |
|---|---|---|
| Task lifecycle v1.0 | Approved | Six statuses and operating rule |
| Task template v1.0 | Proposed | Five-part structure; not explicitly approved |
| Human-driven next-task selection | Approved | AI recommends; user decides |
| GTD / Shape Up / Kanban combined workflow | Approved direction | Adapted combination, not full framework implementations |
| Initiative / Task separation | Approved concept | GitHub data model and linking remain open |
| Priority High / Medium / Low | Approved initial direction | Definitions and criteria remain to be designed |
| WIP limit of one main active Task | Trial direction | Review after practical use |
| GitHub Projects configuration | Not started | Fields, views, relationships, and automation remain open |
| Agent orchestration | Not started | Do not select a framework yet |
| IRSA implementation | Not started | Preserve baseline principles; implementation remains open |
| First product | Not decided | No specific product selected |

## 9. Open questions

1. Final approval or revision of the proposed Task Template.
2. How to represent an Initiative in GitHub (Issue, Project, or another lightweight record).
3. How to link Initiatives to Tasks and display their progress.
4. Which Initiative states and shaping fields are necessary.
5. GitHub Projects fields, views, labels, and prioritization rules.
6. Practical dependency and Blocked-task representation.
7. Exact criteria for High / Medium / Low priority.
8. Whether the one-active-Task WIP limit is useful in practice.
9. AI provider / model and agent orchestration approach.
10. Action Gateway API, authentication, schema, policy rules, and human approval.
11. Communication integrations, backend, database, payment provider, and production hosting.
12. Actual budget and first product.

## 10. Next action

**Immediate next action:** Design the minimum GitHub data model for Initiative and Task: decide how each is represented, how they are linked, and which views are needed to support Intake, Selection / Shaping, and Kanban Execution.

Do not configure extensive automation before this data model and the operating rules are clear.

Before any substantive workflow change, inspect the rationale in `DECISIONS.md` and identify which existing goals or constraints it could affect.

## 11. Update log

| Date | Change |
|---|---|
| 2027-01-01 | Initial context snapshot created from the project handoff and earlier decisions. |
| 2027-01-01 | Added the approved GTD-inspired Intake, Shape Up-inspired Selection / Shaping, Kanban Execution, Human-driven decision model, and Initiative / Task separation. |
