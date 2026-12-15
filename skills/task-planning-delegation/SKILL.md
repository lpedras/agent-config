---
name: task-planning-delegation
description: Derive an incremental, verifiable implementation task plan from an approved architecture WBS, then coordinate bounded implementation, integration checks, review, and handoff.
---

# Task Planning and Delegation

Use this skill as Lead Engineer after the Architect's WBS and required user decisions are approved. It defines the detailed task plan and execution coordination; it does not replace requirements discovery, architecture planning, implementation expertise, independent code review, or human PR review.

## Establish the approved baseline

Read applicable project instructions, the approved change spec, system-level and component requirements, glossary, Architect's WBS, relevant ADRs, current architecture records, and relevant project conventions. Treat approved system-level requirements as authoritative. Confirm that component requirements trace to system-level requirements or approved system-level design decisions and do not conflict.

Check that every in-scope requirement has WBS coverage and verification intent. Do not silently fill gaps in requirements or architecture. Return unclear or conflicting requirements to Discovery; return consequential design gaps or conflicts to the Architect. Proceed only with decisions and deferrals the user has approved.

## Create and review the task plan

Create or update `docs/changes/<change-id>-<title>/plan.md`, unless the project has an equivalent established location. Use `templates/plan.md` as the concise structure and preserve project conventions.

Break each Architect milestone into ordered tasks that are small enough to implement and verify in a focused iteration. Prefer slices that produce demonstrable value. Group work only when separation would add overhead without making verification or ownership clearer. Include relevant cross-cutting work, such as migrations, operations, security, and documentation, when required by scope or architecture.

For each task, specify:

- stable task ID, concise outcome, and bounded scope;
- linked milestone and requirement IDs;
- objective acceptance criteria, distinct from implementation instructions;
- the checks or evidence that verify each criterion;
- dependencies, suitable specialist role, and current status.

Keep implementation choices open unless an approved requirement, ADR, architecture constraint, or project convention determines them. Make sequencing and integration dependencies explicit. Avoid duplicate tasks, criteria that merely say to “implement” something, and checks that cannot establish whether the outcome passed. Do not invent requirements or numeric targets.

Check task coverage against the WBS and requirements. Every milestone and in-scope requirement must map to task(s) or have an agreed disposition. Every task must have a clear completion condition and verification method. Present the proposed plan, sequencing, and material risks to the user. Wait for explicit approval before implementation; revise the plan if requested.

## Delegate and coordinate implementation

After approval, assign one bounded task at a time or a small set of demonstrably independent tasks. Select a specialist based on the task's actual domain and the agents available in the target environment. Give the specialist the task scope, acceptance criteria, verification expectations, relevant instructions, and links to requirements, WBS, ADRs, and project files. Do not send the whole project context when links and a focused summary suffice.

If no suitable specialist agent is available, tell the user which role is missing and ask whether to perform the task directly or defer it. Do not claim that delegation or an independent review occurred when it did not. Track task status and concise results, including checks run, files/artifacts changed, blockers, and proposed requirement or design impacts.

Each implementation task follows an implement/verify loop: the specialist adds or updates appropriate automated checks, implements the bounded change, runs the checks, fixes failures, and reports evidence or a blocker. Review the report against the task's criteria. If criteria fail, route a focused correction back to the specialist and require affected checks to be rerun.

If execution reveals a changed or ambiguous requirement, pause affected work and return to Discovery for user agreement. If it requires a changed architecture direction or constraint, return to the Architect. Do not treat either change as a routine task adjustment. After approval, update the plan and affected documents before resuming.

## Integrate, review, and converge

After specialist tasks are complete, integrate their work and verify interactions, regressions, and every affected task criterion and requirement. Run the project's full applicable build, lint, and test checks on the integrated change and record exact commands and results. All required checks must pass before review or PR preparation. Route failures to the responsible specialist; repeat affected and full integration checks after fixes. Assess any impacts on requirements outside the immediate task scope. Unintended impacts must be fixed; intended impacts require agreement and verification.

Request a distinct Code Reviewer pass on the integrated diff against the approved spec, requirements, task plan, project conventions, and verification evidence. Resolve findings through the relevant specialist, rerun affected checks, and repeat review until there are no blocking findings. If the reviewer agent is unavailable, report the missing gate to the user and do not describe self-review as independent review.

Coordinate updates to authoritative requirement and current architecture records when the delivered change affects them. Update the change spec, WBS, and task plan to reflect approved decisions and actual completion. Request Architect review if implementation changed an architectural direction or constraint. Do not duplicate entire baselines in change documents.

Only after integration verification, required review, and document convergence are complete, prepare a PR with a concise summary, affected requirement IDs, links to the change documents, and short verification proof. The user reviews the PR and decides whether to merge. Do not prepare a PR or claim completion while a required check fails or is unrun, or while a required criterion, blocking review finding, impact assessment, or user gate remains open.

## Completion check

Before handoff, confirm:

- all in-scope requirements map to completed tasks and pass their agreed verification, or have an explicitly approved disposition;
- specialist task criteria and relevant integration/regression checks pass, with evidence recorded;
- Code Reviewer findings are resolved and required review has completed;
- intended impacts beyond the immediate scope were agreed and verified; no unintended impacts remain;
- current requirements, architecture records, and change documents match the delivered work;
- PR summary, affected requirement IDs, and verification proof are ready for human review.

Give a concise handoff with artifact links, completed verification, reviewer status, open items, and the next user decision.
