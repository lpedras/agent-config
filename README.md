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
- **Requirements discovery skill** — provides the detailed questioning, requirements review, glossary, assumptions, open items, and handoff process.

The repository does not yet include an installer. The near-term roadmap includes a repo-local skill for copying selected assets from a chosen release into Codex's global locations. A general CLI or MCP service is deferred until the manual process proves limiting.

## Repository layout

- `agents/codex/` — Codex-native custom agent definitions.
- `skills/` — reusable skill folders, each with a `SKILL.md` entry point.
- `docs/milestones.md` — planned next steps and deferred capabilities.

Stack-specific profiles, automated eval infrastructure, and additional agent platforms are intentionally deferred until supported by concrete use cases.
