# Agent-assisted delivery architecture

## Purpose

This document describes the staged agent process intended for small-team and solo development with Codex. Stages have distinct responsibilities and concise handoffs. The process keeps product decisions and acceptance human-reviewable while allowing agents to plan, implement, and verify bounded work.

The flow is a target working method, not an automatic orchestration system. The user manually starts or delegates each stage. Discovery, Architect, Lead Engineer, Code Reviewer, and Implementation Engineer assets are available; the single-prompt trigger remains planned.

## Flow

```mermaid
flowchart TD
    S["Approved requirements and feature spec"] --> A["Architect: derive milestones in WBS\nLink milestones to requirements and verification"]
    A --> L["Lead Engineer: create ordered task list\nDefine scope, links, acceptance criteria, checks"]
    L --> G{"Plan ready and approved?"}
    G -- "No: revise" --> L
    G -- "Yes" --> D["Lead Engineer delegates bounded tasks"]

    D --> I["Specialist agent: add or update checks,\nimplement, run checks, fix failures"]
    I --> T{"Task criteria pass?"}
    T -- "No: repeat implementation and verification" --> I
    T -- "Blocked or unclear" --> B["Return to Lead Engineer"]
    B --> C{"Requirement or design change needed?"}
    C -- "Requirements change" --> S
    C -- "Architecture change" --> A
    C -- "No: clarify or re-scope task" --> L
    T -- "Yes" --> V["Lead Engineer integrates work and verifies\ninteractions, regressions, affected requirements"]

    V --> Q{"All affected criteria pass\nand impacts are assessed?"}
    Q -- "No: assign fixes" --> D
    Q -- "Yes" --> R["Code Reviewer checks integrated diff\nagainst spec, tasks, and evidence"]
    R --> F{"Blocking findings?"}
    F -- "Yes: fix, verify, review again" --> D
    F -- "No" --> K["Converge documents: update baselines\nand current architecture where needed"]
    K --> P["Lead Engineer creates PR with summary,\naffected requirements, verification proof"]
    P --> H["Human reviews PR and decides whether to merge"]
    H --> HR{"Changes requested?"}
    HR -- "Yes: route through Lead Engineer" --> D
    HR -- "No" --> E["Accepted and merged"]
```

## Stage responsibilities and handoffs

Handoffs should point to the source artifact and summarize only decisions, open items, and verification evidence. Do not copy the full previous stage into a new report.

| Stage | Input | Output | Handoff gate |
|---|---|---|---|
| Discovery | User idea and target project context | Approved feature spec, including scope, requirements, assumptions, agreed open items, and glossary updates | User agrees that scope and requirements are clear enough to plan. Blocking items are resolved; deferred items are explicitly accepted. |
| Architect | Approved feature spec and system/component baselines | High-level WBS milestones, requirement links, verification approach, risks, dependencies, and ADRs when warranted | Each in-scope requirement is addressed by a milestone or explicitly recorded disposition. Significant design decisions are reviewed. |
| Lead Engineer planning | Approved spec, WBS, and relevant ADRs | Ordered, incremental task list with bounded scope, requirement links, acceptance criteria, dependencies, and checks | Plan is feasible, tasks are independently verifiable where practical, and user approves before implementation. A separate plan review is conditional on risk or complexity. |
| Implementation Engineer | One approved task and links to relevant requirements, plan, glossary, and project instructions | Code and automated checks, plus concise results and blockers | Required baseline checks pass before work starts; task criteria and all applicable final build, lint, and test checks pass before handoff. A failed baseline prevents starting; an unresolved final failure blocks completion. |
| Lead Engineer integration | Completed specialist changes | Integrated change and verification of interactions, regressions, and affected requirements | All affected criteria pass; changes to other requirements are assessed, with no unresolved unintended impact. |
| Code review | Integrated diff, spec, task list, and verification evidence | Findings tied to requirements/tasks, or review clear | Blocking findings are fixed and the affected verification is rerun; review repeats until clear. |
| Converge and PR | Reviewed change and evidence | Updated authoritative requirement/architecture records as needed; PR with concise summary, affected requirement IDs, and verification proof | Documents match the delivered change. Human reviews the PR and decides whether to merge. |

## Iteration and stop conditions

- Specialists repeat implementation and verification until their assigned task passes its acceptance criteria or they report a blocker.
- The Lead Engineer integrates work from all specialists and repeats affected integration checks after fixes.
- Required baseline build, lint, and test checks pass before implementation starts. The Implementation Engineer runs the applicable final checks before task handoff; the Lead Engineer repeats the full applicable checks on the integrated change before PR preparation. Any unresolved required check failure blocks completion.
- The Code Reviewer reviews the integrated diff before PR creation. Findings return through the Lead Engineer to the relevant specialist; fixes trigger the appropriate checks and another review.
- If implementation changes the meaning or scope of a requirement, return to Discovery for agreement. If it changes an architectural direction or constraint, return to the Architect. Do not treat either as a routine implementation detail.
- The cycle is complete when all in-scope acceptance criteria pass, affected requirements are verified, review findings are resolved, and there are no unassessed or unintended impacts. Intended impacts on other requirements must be agreed and verified.
- A reviewer agent does not replace human acceptance of product behavior or human review of the PR.

## Project artifact organization

The following is the suggested structure in a project using this process. Existing project conventions take precedence when they provide equivalent authoritative locations.

```text
docs/
  glossary.md
  requirements/
    README.md
    system-requirements.md
  components/
    <component-name>.md
  architecture/
    README.md
    <current-architecture-records>.md
  adr/
    <decision-id>-<title>.md
  changes/
    <change-id>-<title>/
      spec.md
      wbs.md
      plan.md
```

- System-level requirements are authoritative. Component requirements derive from system-level requirements or approved system-level design decisions and must not conflict with either. Keep component requirements in `docs/components/`.
- `spec.md` is the approved Discovery handoff and change history. It links to requirements rather than duplicating the full baseline.
- `wbs.md` records Architect milestones and their requirement/verification links. It is not the current architecture description.
- `plan.md` records the Lead Engineer's ordered tasks and task-level acceptance/verification. Keep tasks in this document until their size makes separate task files useful.
- `docs/architecture/` describes the current architecture. ADRs record durable decisions. During convergence, update these records only when the delivered change changes them.
- The PR links to the change documents and includes concise verification proof. It does not replace the requirements, WBS, or plan.

## Review roles

- The **Code Reviewer** is a distinct, pre-PR check against the agreed spec, task list, scope, code quality, tests, and evidence.
- An **Architect review** is conditional: use it when implementation affects an ADR, system boundary, major interface, or architecture constraint. It is not a second general code review.
- The **Lead Engineer** owns execution coordination, task delegation, integration verification, document convergence coordination, and PR preparation. Specialists retain responsibility for their assigned implementation and task-level checks.
- The **user** approves scope and requirements, reviews the PR, and makes the merge/acceptance decision.
