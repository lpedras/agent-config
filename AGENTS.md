# Working on this repository

This repository develops versioned skills and custom agent definitions for personal use. Keep changes small, usable, and based on real tasks.

## Scope and formats

- Codex is the initial target. Put Codex custom agents in `agents/codex/` using Codex's native TOML format.
- Put reusable skills in `skills/<skill-name>/SKILL.md`. Keep skill content portable where the shared skill format allows it.
- Keep skills and agents as separate asset types. A skill describes a repeatable capability or procedure; an agent defines a role, purpose, and operating boundaries.
- Do not add platform adapters, a universal agent-definition schema, stack profiles, installer code, or eval infrastructure without a concrete use case and a corresponding roadmap item.
- Treat this root `AGENTS.md` as maintainer guidance for this repository, not as the user's global Codex instructions.

## Authoring

- State the intended user, trigger, outcome, and boundaries for each asset. Avoid generic advice that does not change agent behavior.
- Keep the Discovery agent focused on eliciting and confirming requirements. Its skill contains the detailed discovery procedure.
- Prefer established formats and native Codex configuration. Add scripts or supporting files only when they solve a repeated, demonstrated need.
- Keep project documents produced by an asset in the target project. Do not copy sample project requirements or glossaries into this asset repository unless they are deliberate, sanitized examples.
- Keep stack-specific content out of generic assets. Introduce a stack-specific collection only when real use shows that projects need it.

## Quality and evolution

- Use assets on real tasks and refine them from observed outcomes.
- Add manual eval cases after there are enough assets and examples to evaluate meaningfully. Consider automation only after the manual cases become repeatable.
- Version the repository as a whole with Git tags. Do not add per-asset versioning unless a concrete compatibility need emerges.
- Update `README.md` and `docs/milestones.md` when repository scope or near-term plans change.
