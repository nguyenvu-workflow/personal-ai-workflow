# Workflow Context

> **Document status:** Active working context  
> **Version:** 0.2  
> **Last updated:** 2027-01-02  
> **Purpose:** Preserve the current system state and design intent across separate conversations and AI models.

## 1. How to use this document

At the beginning of a new work session:
1. Inspect the latest commit on `main` and the current repository state.
2. Read this file and the complete `DECISIONS.md`.
3. Inspect the relevant decision records before proposing a material change.
4. Check open GitHub Issues and Pull Requests, including their head branches and commits, to identify active work that has not yet reached `main`.
5. If repository access is unavailable, do not infer current state from chat history or memory. Ask for repository access or the latest files.

At the end of a work session:
1. Update the current status and operational checkpoint.
2. Ensure approved decisions and material state changes are recorded in the repository.
3. Keep approved decisions, proposals, rejected options, recorded baselines, and unresolved questions distinct.
4. Preserve decision history; do not rewrite a locked decision record.

This is a current-state snapshot, not a transcript of every conversation.

## 2. Goal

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

### Confirmed constraint — D-011

- Do not use company-owned source code, PDKs, netlists, design data, or confidential documents in personal projects or AI-agent context.

### Other inherited baseline constraints — confirmation required

The following constraints were carried forward from the project handoff. They remain recorded baselines and are not approved rules until individually confirmed:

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

At the end of a work session on a task, update its Projects Status and add a comment with:
```text
Done: ...
Remaining/Blockers: ...
Next: <one concrete next action>
```
A task is not Done merely because an implementation agent reports completion; it must be checked against its acceptance criteria.

### 4.2 Task template — proposed, pending practical test

The revised minimum GitHub Issue description proposed in D-004 is:
- **Objective** — one sentence stating the expected result and why it is needed.
- **Acceptance Criteria** — a checklist of verifiable conditions, each with a way to check it.
- **Out of Scope** — optional; explicitly state work that this Task will not cover.

Do not duplicate Projects Status in the Issue description. Record Issue dependencies using GitHub Issue Relationships rather than duplicating them as free text, except for blockers that are not GitHub Issues. The session-end checkpoint belongs in comments under D-003, not in the static Issue template.

D-004 concerns the Task description template only. Project status automation is a separate configuration and validation concern; do not make template approval depend on an automation test.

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

The approved task lifecycle applies to executable Tasks. Initiative states, GitHub representation, and the exact relationship between Initiatives and Tasks have not yet been designed. Do not assume an Initiative must be represented as a GitHub Project, or that every Task must be a sub-issue. Those are implementation choices still to be evaluated.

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

### 4.6 End-to-end workflow flow

1. **Capture:** record incoming ideas, requests, issues, opportunities, and other work.
2. **Clarify and classify:** understand the input, whether it needs action, and whether it belongs as an Initiative or a directly actionable Task.
3. **Backlog:** retain work that is not selected or ready. A raw idea does not need a detailed implementation plan.
4. **AI analysis and recommendation:** analyze value assumptions, dependencies, uncertainty, risks, and possible next steps. Recommend; do not autonomously commit the user to work.
5. **Human decision:** the user selects, defers, or rejects the proposal.
6. **Shaping:** for a selected Initiative, clarify the problem, intended outcome, first useful scope, effort appetite, assumptions, and significant risks.
7. **Ready:** define executable Tasks sufficiently for implementation.
8. **In Progress:** the user or an agent carries out the Task within granted permissions.
9. **Review / Testing:** verify the result against its Acceptance Criteria.
10. **Done:** mark complete only after the criteria are checked and met. If work cannot continue, record the blocker and checkpoint.

This is a tailored workflow, not a full implementation of GTD, Shape Up, or Kanban.

### 4.7 Human and AI responsibilities

| Activity | AI responsibility | Human responsibility |
|---|---|---|
| Intake | Help capture, clarify, classify, and identify missing information | Correct classification when needed |
| Analysis | Analyze the problem, dependencies, assumptions, risks, and alternatives | Evaluate material assumptions |
| Selection | Recommend what to consider next and explain why | Decide what to select, defer, or reject |
| Shaping | Draft scope, first useful slice, Acceptance Criteria, and risk list | Approve scope and commitment |
| Execution | Perform assigned work within granted permissions | Supervise and resolve important trade-offs |
| Review | Run checks and report evidence and failures | Decide consequential acceptance and release |

AI recommendation is not authorization. Priority does not automatically trigger execution.

### 4.8 Explicitly out of scope for the current workflow version

- Autonomous AI selection or commitment to the next Initiative or Task.
- Full Scrum or Shape Up implementations.
- Numeric RICE scoring and complex prioritization algorithms.
- Full agent orchestration design.
- Action Gateway, policy engine, approval interface, and audit-log implementation.
- Premature GitHub Projects automation.

These may be revisited when practical evidence or a clear need exists.

## 5. Platform and operational source of truth

GitHub is the selected central platform.

Intended responsibilities:
- Repository: source code and durable system documentation.
- GitHub Issues: executable Task descriptions and acceptance criteria.
- GitHub Projects: operational status and useful task / initiative views, once configured.
- GitHub Actions: CI and automation when needed.

Project #1 has a limited set of lifecycle automation controls configured and validated as described in §5.1 and D-012. This is only a partial configuration: the complete Task lifecycle mapping, Initiative representation, Initiative–Task relationships, and operational views are not yet configured or approved.



### 5.1 Limited GitHub Projects configuration — partially configured and validated on 2027-01-02

The following limited controls were confirmed for Project #1 and passed the disposable-Issue validation recorded in D-012. This does not mean the GitHub Projects data model or Task lifecycle is fully configured. The test used `Todo` only as a temporary non-Done value to test automation; `Todo` is not one of the six approved D-003 Task statuses and must not be treated as an approved lifecycle value. The mapping of the six approved statuses to Project #1, Initiative representation and links, and operational views remain unconfigured or unverified. Recheck the settings and rerun the procedure if the Project, repository settings, or GitHub automation behavior changes:

- GitHub Projects Status is intended to be the sole authoritative Task lifecycle status. Keep Issue status synchronization off. Native Issue statuses may be unavailable unless the account has access to GitHub's preview.
- Disable the Project workflow **Item closed** so closing an Issue does not independently set its Project Status to Done.
- Enable **Auto-close issue** when the Project Status becomes Done.
- Disable the repository setting **Auto-close issues with merged linked pull requests**.
- Do not use closing keywords such as `close #N`, `closes #N`, `fix #N`, `fixes #N`, `resolve #N`, or `resolves #N` in PR descriptions or commit messages. Use a non-closing reference such as `Refs #N`.
- The Project workflow **Pull request merged** changes the status of the PR item itself when that PR is in the Project; it does not set the linked Issue's Task status. Disable it only if that automatic PR-item status change is unwanted. It is not a Task Issue safeguard.
- When a Task is cancelled or superseded, close it with reason `not planned`, comment the reason and replacement reference if applicable, then archive the Project item.
- For duplicates, close with reason `duplicate`, identify the original Issue, and archive the Project item manually if automatic archiving does not do so.
- If a Task Issue is reopened, set its Project Status to Ready or In Progress manually according to its actual state.

Dependency rules:
- An Issue `blocked by` relationship records a dependency; it does not by itself mean the Task Status is Blocked.
- Blocked means no useful in-scope work can continue. Record non-Issue causes in a comment.
- A closed blocker is not necessarily resolved; inspect its outcome and closing reason before unblocking dependent work.
## 6. Documentation and continuity

The repository has two core continuity documents and one entry point:
- `WORKFLOW_CONTEXT.md`: goal, current state, confirmed constraints, accepted workflow, operating model, open questions, and active Issue / next work reference.
- `DECISIONS.md`: decision records, rationale, alternatives actually discussed, consequences, review conditions, and status.
- `README.md`: entry point and instructions for starting with the two core documents.

The former `WORKFLOW_MODEL.md` content is incorporated into this context document. Preserve its end-to-end flow, AI / human responsibility split, and explicit out-of-scope boundaries here. Do not recreate a separate model document unless a future decision establishes a distinct need.

D-009 defines the repository as the durable continuity source and requires end-of-session updates. D-010 supplements it: when the user explicitly approves or rejects a material proposal, record that decision in `DECISIONS.md` immediately and update this context if the current state changes. Do not wait until session end to record a newly approved decision.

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
| Task template v2.0 | Proposed | Objective + Acceptance Criteria; optional Out of Scope; Project automation test tracked separately in D-012 |
| Human-driven next-task selection | Approved | AI recommends; user decides |
| GTD / Shape Up / Kanban combined workflow | Approved direction | Adapted combination, not full framework implementations |
| Initiative / Task separation | Approved concept | GitHub data model and linking remain open |
| Priority High / Medium / Low | Approved initial direction | Definitions and criteria remain to be designed |
| WIP limit of one main active Task | Trial direction | Review after practical use |
| Two-document continuity system | Approved (D-005) | Context + Decisions; README is the entry point |
| Company-data separation constraint | Approved (D-011) | No company-owned source code or confidential design data in personal projects or AI-agent context | 
| Project lifecycle automation | Approved (D-012) | Required settings confirmed and disposable-Issue Tests A/B passed; rerun if configuration or platform behavior changes |
| Immediate decision recording | Approved (D-010) | Record user-approved material decisions when approved; supplements D-009 |
| GitHub Projects configuration | Partially configured | A limited set of Project #1 lifecycle automation controls was validated under D-012; complete Task lifecycle mapping, Initiative data model, links, and views remain open |
| Agent orchestration | Not started | Do not select a framework yet |
| IRSA implementation | Not started | Preserve baseline principles; implementation remains open |
| First product | Not decided | No specific product selected |

## 9. Open questions

1. Review whether the proposed Task description template in D-004 should be approved or revised; this decision is independent of the completed D-012 automation test.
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
| 2027-01-02 | Consolidated the conceptual model into this context document; recorded the two-document continuity system, immediate decision-recording rule, and confirmed company-data separation constraint. |
| 2027-01-02 | Recorded the reproducible GitHub Projects lifecycle validation for D-012; Tests A and B passed on Project #1 using disposable Issue #4. |
| 2027-01-02 | Clarified that GitHub Projects is only partially configured, documented the Todo test-value distinction, and added open-PR inspection to session startup. |
