---
name: run-delivery-process
description: Start the agreed Codex delivery process from a project or change idea. Coordinate Discovery, Architect, Lead Engineer, Implementation Engineer, and Code Reviewer agents with fresh stage contexts and explicit human approval gates. Use when asked to run the full process; skip for a single-stage task.
---

# Run Delivery Process

Use this entry skill when the user asks to take a new project or meaningful change through the repository's full staged delivery process. The primary Codex thread coordinates the stages; each stage is performed by its named custom agent in a separate subagent context. This skill uses Codex's native subagent support and does not require a separate coordinator agent or script.

The coordinator preserves the user's intent, relays questions and approvals, and ensures stages hand off through their agreed artifacts. It does not replace the stage agents or make product, domain, or architecture decisions for the user.

## Preconditions

Before starting, confirm that Codex subagent delegation is available in this session and that the required named agents and skills are installed and discoverable:

- `discovery` with `requirements-discovery`;
- `architect` with `architecture-planning`;
- `lead-engineer` with `task-planning-delegation`;
- `implementation-engineer` with `implementation-workflow`, `behavior-driven-development`, and `test-driven-development`;
- `code-reviewer` with `code-review`.

If delegation or a required asset is unavailable, stop before starting the process. Tell the user what is missing and where the process is blocked. Do not silently perform a stage in the coordinator's context, omit it, or claim that a missing review occurred. The user can install the assets or choose a manual stage-by-stage fallback.

Read the target project's applicable `AGENTS.md` and relevant document locations. Give each stage agent the user request, the minimum relevant project context, and links to authoritative artifacts. Do not forward the entire conversation when a concise handoff and source links are enough.

## Coordinate stages and user gates

Run the dependent stages in order. Use a fresh subagent context for each stage and name the corresponding custom agent explicitly. Keep the primary thread focused on user questions, approvals, and concise stage summaries. Route each stage's question to the user and forward the user's answer to that same agent before it continues. Do not infer approval from silence or from approval at a different stage.

### 1. Discovery

Start `discovery` with the user's idea and target project context. Let it ask focused, adaptive questions and establish scope, functional and non-functional requirements, assumptions, open items, and agreed glossary terms. Relay its questions to the user and return the answers to Discovery.

Before any Discovery documents are created or updated, present the proposed understanding, requirements review, glossary changes, assumptions, open items, and document changes to the user. Wait for explicit agreement. Then let Discovery create or update the approved documents. Do not treat agreement to create documents as approval to implement.

Proceed only when blocking questions are resolved and any deferred open items are explicitly accepted. Hand the approved artifact links and user decisions to the Architect.

### 2. Architecture

Start `architect` with the approved Discovery artifacts, relevant requirements, glossary, current architecture, and ADRs. It reviews architecture needs, records consequential decisions when warranted, and creates the requirement-linked WBS with verification intent.

Present significant design decisions, architecture impacts, and the WBS to the user. Wait for explicit review and approval before treating them as approved or continuing to detailed planning. If the user asks for changes, return them to the Architect. After approval, hand the approved WBS, ADRs, and relevant source links to the Lead Engineer.

### 3. Detailed plan

Start `lead-engineer` with the approved requirements, WBS, ADRs, and project conventions. It creates an ordered, incremental task plan with bounded scope, requirement links, acceptance criteria, checks, dependencies, and suitable roles.

Present the proposed plan and material risks to the user. Wait for explicit approval before implementation. Revise the plan through the Lead Engineer if requested.

### 4. Implementation and integration

After plan approval, let the Lead Engineer coordinate the tasks and delegate each bounded implementation task to `implementation-engineer`. A task may cover a coherent end-to-end slice across UI, backend, and other layers. Run shared-file work sequentially unless the Lead Engineer has established that parallel tasks are independent and safe.

Each task must start from a passing baseline of the project's applicable required checks. The Implementation Engineer uses approved behavior examples and test-first development where appropriate, follows the glossary and approved architecture, and runs all applicable required build, lint, and test checks before handoff. A failed baseline prevents implementation from starting. Any required check that fails or cannot be run blocks task completion; no broken or unverified task is handed off as complete.

The Lead Engineer integrates completed tasks, verifies interactions, regressions, and affected requirements, and runs the full applicable build, lint, and test checks on the integrated change. Requirement ambiguity or a proposed change to agreed behavior returns to Discovery. A change to an architecture direction or constraint returns to the Architect. Update the plan and affected artifacts only after the user approves the decision.

### 5. Independent code review

After integration checks pass, start `code-reviewer` with the integrated diff and links to the approved spec, requirements, task plan, relevant architecture records, and verification evidence. The reviewer returns actionable findings without editing files.

If blocking findings exist, return them to the Lead Engineer to route to the Implementation Engineer. Require fixes, affected checks, and another review of the revised diff. Repeat until there are no blocking findings. Record the disposition of non-blocking observations. If review reveals a requirements or architecture issue, return it to the relevant earlier stage and obtain user agreement before continuing.

### 6. Document convergence and PR

After review is clear, the Lead Engineer coordinates updates to authoritative system/component requirements, current architecture records, ADRs, the change spec, WBS, and plan as warranted by the delivered change. Keep change documents linked to authoritative baselines rather than duplicating them.

The Lead Engineer then reruns the full applicable build, lint, and test checks on the final integrated changes. Prepare the PR only when all required checks pass, task and requirement verification is complete, blocking review findings are resolved, and documents match the delivered change. The PR includes a concise summary, affected requirement IDs, links to change documents, and short verification proof. The user reviews the PR and decides whether to merge; the skill does not approve or merge it.

## Pauses, loops, and completion

At every user gate, pause the process and ask only for the decision needed to continue. State the gate, link the proposed artifacts, and keep the summary short. When the user responds, continue the same process from that point and pass the decision to the responsible stage agent.

Return to Discovery for changed, ambiguous, or conflicting requirements. Return to the Architect for changed architecture direction or constraints. Do not bypass these loops by editing the implementation plan alone.

The process is ready for human PR review only when all in-scope criteria pass, affected requirements are verified, required build/lint/test checks pass on the final integrated change, blocking code review findings are resolved, document convergence is complete, and no unintended impacts remain unassessed. Finish with links to the approved artifacts and PR, concise verification evidence, non-blocking observations or deferred items, and the user's remaining decision.
