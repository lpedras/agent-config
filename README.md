# Agent Config

A versioned source repository for developing reusable agent skills and custom agents for personal Codex use.

## Scope

- Start with Codex-native custom agents and skills in the open Agent Skills format.
- Keep skills broadly reusable; add stack-specific guidance when real projects need it.
- Keep agent definitions in the target agent's native format. OpenCode and other tools are future, use-case-driven work.
- Use Git tags to identify repository-wide releases. A tag represents the complete asset snapshot.
- Develop assets through real use, then add a small manual eval set before considering automated eval tooling.

This repository is the source of truth. It is not itself a global Codex configuration directory. The root `AGENTS.md` guides work on this repository; it is not intended to be copied as your global instructions.

## Current assets

- **Discovery agent** — leads requirements discovery for a new project or meaningful change.
- **Requirements discovery skill** — provides the discovery process, requirements-quality guidance, system/component traceability rules, and a standardized handoff template.
- **Architect agent** — reviews approved requirements, records consequential design decisions, and creates a verification-aware, requirement-linked WBS.
- **Architecture planning skill** — guides the Architect analysis and WBS handoff; includes a concise WBS template.
- **Lead Engineer agent** — derives and coordinates incremental implementation tasks, verifies integration, and prepares reviewed changes for human PR review.
- **Task planning and delegation skill** — guides the task plan, implementation loops, integration, review, and concise handoffs; includes a `plan.md` template.
- **Code Reviewer agent** — independently checks integrated changes against requirements, task criteria, and verification evidence before PR creation.
- **Code review skill** — defines review scope, actionable finding severity, and a concise review report.
- **Implementation Engineer agent** — implements an approved bounded task, including coherent end-to-end work across application layers, and requires passing project checks before handoff.
- **Implementation workflow skill** — defines clean-baseline, domain-language, and final verification gates.
- **Behavior-driven development skill** — turns approved acceptance criteria into concrete, traceable behavior examples.
- **Test-driven development skill** — guides a focused red-green-refactor loop and passing final checks.
- **Delivery process skill** — starts the full staged process from one prompt, delegates each stage to a fresh Codex subagent context, and relays explicit human approvals.

## Delivery process

The intended staged process and handoff contracts are documented in [docs/architecture.md](docs/architecture.md). The [delivery process skill](skills/run-delivery-process/SKILL.md) coordinates the Discovery, Architect, Lead Engineer, Implementation Engineer, and Code Reviewer agents through Codex subagents.

The repository includes a repo-local installer skill at `.agents/skills/install-assets/`. It copies selected assets from the current checkout to Codex user-wide or project-local locations and checks for existing destinations before overwriting. It is maintainer tooling, not part of the installable asset catalog. Remote retrieval, version selection, and update tracking are deferred to a follow-up script task in the roadmap.

## Repository layout

- `agents/codex/` — Codex-native custom agent definitions.
- `skills/` — reusable skill folders, each with a `SKILL.md` entry point and any supporting templates.
- `.agents/skills/install-assets/` — repo-local maintainer skill for copying selected assets from this checkout.
- `docs/architecture.md` — staged agent delivery process, handoffs, iteration loop, and project artifact layout.
- `docs/milestones.md` — planned next steps and deferred capabilities.

Stack-specific profiles, automated eval infrastructure, and additional agent platforms are intentionally deferred until supported by concrete use cases.
