# Workflow Model

> **Status:** Approved conceptual direction; implementation details remain open  
> **Version:** 1.0  
> **Date:** 2027-01-01

## 1. Purpose

Define a lightweight workflow for a personal product-development system supported by AI agents. The workflow must preserve human control over product choices while reducing repetitive intake, analysis, coordination, and execution overhead.

This document records the current conceptual model. It does not define GitHub Projects fields, automation, agent orchestration, or a complete security implementation.

## 2. Combined approach

Use three complementary practices, each for a different part of the workflow:

| Area | Inspiration | Responsibility |
|---|---|---|
| Intake | GTD | Capture, clarify, and classify incoming items |
| Selection and shaping | Shape Up | Decide whether an idea is worth investing in; clarify the problem, scope, appetite, assumptions, and risks |
| Execution | Kanban | Visualize work, manage flow, and avoid excessive parallel work |

This is a tailored combination, not a full implementation of GTD, Shape Up, or Kanban.

Human-driven decision making is a cross-cutting rule: AI analyzes and recommends; the user makes the final selection and start decision.

## 3. Work item hierarchy

### 3.1 Initiative

An Initiative represents a product idea, problem, opportunity, or larger outcome that needs evaluation and shaping.

Example: build a mini web app that helps a defined group solve a specific recurring problem.

An Initiative is not automatically a ready-to-build project. It may remain in the backlog, be rejected, be deferred, or be selected for shaping.

### 3.2 Task

A Task is a concrete unit of execution that can be assigned, implemented, and checked.

Example: implement validation for a particular form field.

An Initiative can generate multiple Tasks after it has been selected and shaped. Avoid creating detailed implementation tasks for every raw idea.

### 3.3 Relationship

Conceptually:

`Initiative 1 ─── 0..N Tasks`

The exact GitHub representation and linking mechanism are not decided yet. Do not assume that an Initiative must be a GitHub Project or that every Task must be a sub-issue until that data model is evaluated.

## 4. End-to-end flow

1. **Capture:** record new ideas, requests, issues, opportunities, and other incoming work.
2. **Clarify and classify:** understand what the input is, whether it needs action, and whether it belongs as an Initiative or a directly actionable Task.
3. **Backlog:** retain work that is not yet selected or ready. A backlog item does not need a fully detailed implementation plan.
4. **AI analysis and recommendation:** analyze value, assumptions, dependencies, uncertainty, risk, and possible next steps. Recommend; do not autonomously commit the user to work.
5. **Human decision:** the user selects, defers, or rejects the proposal.
6. **Shaping:** for a selected Initiative, make the problem, intended outcome, first useful scope, effort appetite, assumptions, and significant risks clear enough to make a deliberate commitment.
7. **Ready:** create and define the executable Tasks sufficiently for implementation.
8. **In Progress:** an agent or the user carries out the Task.
9. **Review / Testing:** verify the result against the acceptance criteria.
10. **Done:** mark complete only after the criteria are checked and met. If blocked, record the blocker and a concrete next action.

The approved task lifecycle is Backlog → Ready → In Progress → Review / Testing → Done, with Blocked as an exceptional state.

## 5. Human and AI responsibilities

| Activity | AI responsibility | Human responsibility |
|---|---|---|
| Intake | Capture support, clarify, classify, identify missing information | Correct classification when needed |
| Analysis | Analyze problem, dependencies, value assumptions, risk, and alternatives | Evaluate material assumptions |
| Selection | Recommend what to consider next and explain why | Decide what to select, defer, or reject |
| Shaping | Draft scope, first slice, acceptance criteria, and risk list | Approve scope and commitment |
| Execution | Carry out assigned work within granted permissions | Supervise and resolve important trade-offs |
| Review | Run checks and report evidence / failures | Decide on consequential acceptance and release |

AI recommendation is not authorization. Priority does not automatically trigger execution.

## 6. Initial prioritization and flow controls

- Use three qualitative priority levels: High, Medium, Low.
- Priority criteria still need to be defined. Do not invent a numeric score.
- Initially, trial a WIP limit of one main active Task at a time to reduce context switching.
- Review the WIP limit after practical use; it is an initial operating experiment, not a permanent constraint.
- Defer RICE until there is credible product or user data for its inputs.
- Do not impose Scrum ceremonies, fixed sprints, or Shape Up's original six-week cycle in the initial system.

## 7. Task completion rules

The approved minimum Task lifecycle is:

| Status | Meaning |
|---|---|
| Backlog | Captured, but not yet ready to execute |
| Ready | Objective, scope, and completion criteria are sufficiently clear |
| In Progress | Work is being carried out |
| Review / Testing | The result is checked against acceptance criteria |
| Done | Acceptance criteria have been checked and met |
| Blocked | Exceptional state when a blocker or dependency prevents progress |

At the end of a work session on a Task, record:
- Current status.
- Work completed.
- Remaining problems or blockers.
- A concrete Next Action.

A Task is not Done solely because an agent says its implementation is complete.

## 8. GitHub implementation boundary

GitHub is the selected central platform, but its data model is not yet configured.

The next design step is to decide:
1. How an Initiative is represented.
2. How an executable Task is represented.
3. How Tasks link to their parent Initiative.
4. Which fields belong on each type.
5. Which views support Intake, Selection / Shaping, and Execution.
6. How dependencies and Blocked work are displayed.

Do not add broad automation before these decisions are clear.

## 9. Explicitly out of scope for this version

- Autonomous AI selection and commitment to the next Initiative or Task.
- Full Scrum or Shape Up implementations.
- Numeric RICE scoring.
- Complex prioritization algorithms.
- Full agent orchestration design.
- Action Gateway, policy engine, approval interface, and audit-log implementation.
- Premature GitHub Projects automation.

These items may be revisited when the workflow has practical evidence or a clear need.
