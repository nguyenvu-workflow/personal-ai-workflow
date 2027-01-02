# Decision Log

> **Document status:** Active decision record  
> **Version:** 0.2  
> **Last updated:** 2027-01-02  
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

Status transitions:
- Proposed records may be revised while they remain Proposed.
- Proposed may become Approved, Rejected, or Superseded after an explicit user decision.
- Approved may become Superseded when a later Approved decision replaces it.
- Recorded baseline remains distinct from Approved; confirm each baseline constraint before enforcing it. A baseline may become Superseded when replaced.
- Approved, Rejected, Superseded, and Recorded baseline records are locked against substantive rewriting. Preserve their original content; record reconsideration or replacement with a new Decision ID and link the records.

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

## D-004 — Use a minimal task template

**Status:** Proposed  
**Source:** Revised proposal discussed with the user; final status not yet explicitly confirmed after separating the automation test  
**Date:** 2027-01-02

### Context
Tasks need a concise description that lets a person or agent understand the intended result and verify completion. The workflow is operated by one person, so the template should not require fields that GitHub already manages or that become stale quickly.

### Proposal
Use this minimum GitHub Issue description:

```markdown
## Objective
<!-- One sentence: the expected result and why it is needed -->

## Acceptance Criteria
- [ ] <!-- Verifiable condition, and how to check it -->

## Out of Scope (optional)
<!-- Explicitly state what this Task will not cover -->
```

- Objective and Acceptance Criteria are required.
- Out of Scope is optional.
- Use GitHub Issue Relationships for Issue dependencies; record non-Issue blockers in a comment when necessary.
- Do not duplicate Projects Status or the session-end checkpoint in the static Issue description.
- Follow D-003 for session-end updates.

### Rationale
A small template reduces administrative overhead. Verifiable Acceptance Criteria are the primary completion check. GitHub relationships avoid duplicating dependency data, while comments are better suited to changing session checkpoints.

### Alternatives considered
The earlier five-part template (Objective, Scope, Acceptance Criteria, Dependencies, Next Action) was considered too repetitive or likely to become stale.

### Review conditions
Review the template after using it on real Tasks to determine whether Objective and Acceptance Criteria are sufficient and whether optional Out of Scope is useful. Project automation validation is tracked separately in D-012.

---

## D-005 — Establish a two-document continuity system

**Status:** Approved  
**Source:** Explicit user confirmation in the conversation on 2027-01-02  
**Date:** 2027-01-02

### Context
The workflow is designed across many conversations. It needs a durable current-state record and a separate decision history, without maintaining overlapping model documents.

### Decision
Maintain two core documents:
- `WORKFLOW_CONTEXT.md` — original goal, confirmed constraints, current system state, accepted workflow and operating model, open questions, and active Issue / next work reference.
- `DECISIONS.md` — decision records, rationale, alternatives actually discussed, consequences, review conditions, and status.

Use `README.md` as the repository entry point and specify the reading order. GitHub Issues / Projects remain the operational task system once configured.

Incorporate the former `WORKFLOW_MODEL.md` content into `WORKFLOW_CONTEXT.md`, preserving:
- The end-to-end workflow flow.
- The division of responsibilities between AI and the human.
- The explicit out-of-scope boundaries.

After migration, delete `WORKFLOW_MODEL.md` and remove its links from README and Context.

### Rationale
The context document answers “where are we and how does the workflow operate now?” The decision log answers “what was decided, why, and with what consequences?” A separate model document would duplicate content without serving a distinct role.

### Consequences
- Read `WORKFLOW_CONTEXT.md` and `DECISIONS.md` at the start of a work session.
- Keep README as a short entry point, not a third continuity record.
- Do not recreate a separate model document unless a future approved decision establishes a distinct need.
- Keep the two core documents concise and avoid transcripts.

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


---

## D-010 — Record material decisions immediately upon user approval

**Status:** Approved  
**Source:** Explicit user confirmation in the conversation on 2027-01-02  
**Date:** 2027-01-02

### Context
D-009 establishes the repository as the durable continuity source and requires end-of-session updates. Waiting until session end to record a newly approved decision risks losing or misclassifying the decision if the session is interrupted.

### Decision
When the user explicitly approves or rejects a material proposal, record the decision in `DECISIONS.md` immediately. Update `WORKFLOW_CONTEXT.md` at the same time if the decision changes the current workflow, status, constraints, or open questions.

This rule supplements D-009; it does not replace its end-of-session continuity update.

### Rationale
The decision log should reflect the user's actual approval point, not the time when the conversation happens to end.

### Consequences
- Do not wait until session end to record a newly approved or rejected material decision.
- Do not infer approval from silence, lack of objection, or PR merge alone.
- Use the repository's normal branch-and-PR review process for documentation changes.


---

## D-011 — Keep company-owned and confidential engineering data out of personal projects

**Status:** Approved  
**Source:** Explicit user confirmation in the conversation on 2027-01-02  
**Date:** 2027-01-02

### Context
The user works in the semiconductor industry. Personal AI-assisted projects and their agents must remain separated from company-owned intellectual property and confidential engineering information.

### Decision
Do not use company-owned source code, PDKs, netlists, design data, or confidential documents in personal projects or in any AI-agent context used for those projects.

This restriction applies whether the data is copied directly, uploaded as an attachment, placed in a repository, or supplied to an agent through another context path.

### Rationale
This preserves separation between personal work and company-owned or confidential material.

### Consequences
- Keep personal project repositories, files, prompts, and agent contexts free of the prohibited company material.
- Do not treat this restriction as permission to use anonymized or transformed company data; obtain appropriate authorization before using any material derived from company information.
- This decision confirms only the company-data separation constraint. Other inherited baseline constraints remain unconfirmed unless separately approved.


---

## D-012 — Validate GitHub Projects Task lifecycle automation separately from the Task template

**Status:** Approved  
**Source:** User explicitly approved recording and adopting D-012 after the required preconditions were confirmed and both disposable-Issue tests passed on 2027-01-02  
**Date:** 2027-01-02

### Context
The earlier D-004 review condition tested Project automation rather than the quality of the Task description template. The automation also depends on specific Project and repository settings; with defaults, closing an Issue as `not planned` may trigger an unwanted status change.

### Decision
For the tested GitHub Project configuration, use GitHub Projects Status as the authoritative Task lifecycle field and apply these safeguards:

1. Project–Issue status synchronization is off.
2. The Project workflow `Item closed` is off.
3. The Project workflow `Auto-close issue` is on for the Project Status value `Done`.
4. The repository setting `Auto-close issues with merged linked pull requests` is off.
5. Validate the behavior with a disposable Issue before relying on the configuration.

The `Pull request merged` Project workflow affects the PR item itself when that PR is in the Project, not the linked Task Issue. Its setting should be chosen according to whether automatic PR-item status changes are wanted; it is not a safeguard for the Task Issue lifecycle.

Do not use Issue-closing keywords such as `close #N`, `closes #N`, `fix #N`, `fixes #N`, `resolve #N`, or `resolves #N` in PR descriptions or commit messages for a Task that has not passed its Acceptance Criteria. Use non-closing references such as `Refs #N`.

### Reproducible validation procedure
For a future rerun, create a fresh disposable Issue and add it to the target Project. Recheck all four settings above rather than assuming they have not changed.

**Test A — close as not planned**
1. Set the disposable Issue's Project Status to `Todo` or another non-Done value.
2. Record the visible Project Status before closing (preferably with a screenshot).
3. Close the Issue using GitHub's close action and select reason `not planned`; do not use a PR merge or closing keyword.
4. Verify the Issue is closed with `state_reason: not_planned`.
5. Refresh the Project view and verify its Status remains the exact non-Done value recorded in step 2.

Expected: closing the Issue as not planned does not set Project Status to Done.

**Test B — set Project Status to Done**
1. Reopen the same disposable Issue and verify its Issue state is Open.
2. Change its Project Status to `Done`.
3. Do not manually close the Issue.
4. Wait for automation, then refresh/re-fetch the Issue.
5. Verify `state: closed` and `state_reason: completed`.

Expected: changing Project Status to Done automatically closes the Issue as completed.

**Evidence to retain**
- Project screenshots or equivalent UI records showing the Project Status before and after each action.
- GitHub Issue state and `state_reason` after each close operation.
- Available timestamps for close/reopen transitions.
- If Project v2 field-change history cannot be retrieved through the available API, explicitly distinguish user/UI observations from independently verified Issue API fields. The Issue events endpoint may not expose before/after Project Status values.
- Keep PR descriptions and commit messages free of Issue-closing keywords during the test; use `Refs #N` for non-closing references.

### Validation record — 2027-01-02
Tested on Project #1 using disposable Issue #4:
- Preconditions 1–4 were explicitly confirmed by the user; Issue #4 was added to Project #1.
- **Test A: PASS.** The user confirmed Project Status was `Todo` before closing and remained `Todo` after closing as not planned. The GitHub Issue record independently showed `state: closed`, `state_reason: not_planned`, `closed_at: 2027-01-02T03:34:34Z`.
- **Test B: PASS.** Issue #4 was reopened (reopen operation verified at `2027-01-02T03:38:46Z`). The user changed Project Status to `Done` and did not manually close the Issue. The GitHub Issue record then showed `state: closed`, `state_reason: completed`, `closed_at: 2027-01-02T03:39:42Z`.
- Evidence limitation: Project Status values and the manual Status change were confirmed by the user from the Project UI; Issue state/reason were independently checked through the GitHub Issue record. The available connector could not retrieve Project v2 field-change history, and no screenshots were attached to the test record.

### Rationale
Separating the automation test from D-004 prevents a Task template decision from depending on unrelated Project configuration. Explicit preconditions and a repeatable procedure make the test meaningful and allow later revalidation.

### Review conditions
Re-run this procedure if any relevant Project/repository setting changes, the Project is recreated, or GitHub changes the behavior. Treat the result as validation of the tested configuration, not a guarantee that GitHub automation will never change.

---

## D-013 — Require explicit authorization for repository writes

**Status:** Proposed — awaiting explicit user approval  
**Source:** Proposed in the conversation on 2027-01-02; the user authorized the specific edits to PR #3, not blanket repository-write authority  
**Date:** 2027-01-02

### Context

An AI connector may technically expose repository write operations. Technical capability must not be interpreted as user authorization, and authorization for one bounded change must not be generalized to unrelated writes or future sessions.

### Proposal

Apply the following operating rules to AI work in this repository:

1. Read-only inspection may be performed within the repository access already granted.
2. Before writing or mutating repository content or state, the AI must obtain explicit user authorization that identifies the intended scope. This includes editing files, creating or updating branches, commits, Issues, comments, labels, and Pull Requests.
3. Do not push commits directly to main.
4. Do not merge Pull Requests. The user retains the merge decision and performs the merge.
5. Authorization to make a specified change on a PR branch does not authorize merging the PR, changing main, changing repository visibility or settings, changing access permissions, or modifying secrets and deployment configuration. Those actions require separate explicit authorization.

### Rationale

The repository is the durable source of project state. Requiring explicit, bounded authorization for writes preserves human control and prevents connector capabilities or prior approvals from being treated as general permission.

### Consequences and limitations

- A user-approved action should be limited to the named repository, target branch or item, and requested change.
- If the scope expands materially or an unexpected side effect is required, stop and ask again.
- These are operating rules for AI behavior; recording them does not technically prevent a GitHub user, token, app, or other integration with sufficient permissions from writing to the repository.
- Branch protection can provide an additional technical safeguard when available and configured, but it does not replace explicit authorization.

### Review conditions

Review after the workflow has been used for several real repository changes, or if repository permissions, GitHub plan features, or the connected tools change.
