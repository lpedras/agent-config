# Milestones

This is the working roadmap for the repository. Releases are versioned as whole-repository Git tags; a tag identifies one complete snapshot of the assets.

## First usable slice

- [x] Add maintainer guidance and a concise repository overview.
- [x] Add the initial Codex Discovery agent and requirements-discovery skill.
- [ ] Create a repo-local install skill that copies selected assets from a chosen repository tag into Codex's global locations.
  - Inspect the destination before copying.
  - Do not overwrite existing files unless the user explicitly chooses to.
  - Keep the skill outside the installable asset catalog.
- [ ] Use the Discovery assets on a real project or meaningful change and record where the questions, requirements review, glossary process, or handoff need improvement.

## Improve quality from real use

- [ ] Add a small set of manual discovery eval cases and a review rubric after more assets and real examples exist.
- [ ] Review outcomes manually and refine the assets from demonstrated gaps.
- [ ] Consider an automated eval runner only after the cases and evaluation method are stable and repetitive.

## Expand the agent and skill library

- [ ] Add an Architect agent when a real handoff needs architecture analysis and a requirement-linked work breakdown structure.
- [ ] Add other generic agents and skills as concrete project needs emerge.
- [ ] Add stack-specific skills and agents when real projects need them; C#/.NET is a likely first profile, but defer its structure until there is an actual use case.
- [ ] Decide how stack-specific collections are described and installed into project-local Codex locations.

## Improve installation when needed

- [ ] Consider making the installer skill globally available so any Codex session can install or update assets from this repository.
- [ ] If manual copying becomes limiting, design a small CLI to inspect available assets, show an install/update plan, install selected assets, and detect local changes to installed files.
- [ ] Preserve the source release and installed-file state so the CLI can show local edits before an update; require explicit user choice before overwriting them.
- [ ] Consider an MCP interface only if agents need a useful interface to the CLI.

## Consider other agent platforms

- [ ] Evaluate OpenCode support when there is a concrete use case. Keep skills in the shared skill format and add native OpenCode agent definitions only for agents that are useful there.
- [ ] Revisit other platforms individually when a use case justifies the added formats and maintenance.
