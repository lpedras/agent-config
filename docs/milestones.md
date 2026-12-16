# Milestones

This is the working roadmap for the repository. Releases are versioned as whole-repository Git tags; a tag identifies one complete snapshot of the assets.

## Next workflow assets

- [ ] Create the stage agents and skills needed for the agreed delivery process:
  - [x] Architect agent and architecture-planning skill with a concise WBS handoff.
  - [x] Lead Engineer agent and task-planning/delegation skill with a concise plan template.
  - [x] Code Reviewer agent and review skill.
  - [x] A generic Implementation Engineer agent with reusable BDD, TDD, and task implementation/verification skills; it can handle coherent end-to-end slices across layers.
- [x] Add a single-prompt delivery entry skill that coordinates the stages with Codex subagents and pauses at the agreed human decisions and handoffs.

## Install for use in another repository

- [x] Add maintainer guidance and a concise repository overview.
- [x] Add the initial Codex Discovery agent and requirements-discovery skill.
- [x] Standardize discovery handoffs with a template and system/component requirements traceability guidance.
- [ ] Create a repo-local install skill that copies selected assets from a chosen repository tag into Codex's global locations.
  - Inspect the destination before copying.
  - Do not overwrite existing files unless the user explicitly chooses to.
  - Keep the skill outside the installable asset catalog.

## Validate assets in another repository

- [ ] Use the Discovery assets on a real project or meaningful change and record where the questions, requirements review, glossary process, or handoff need improvement.
- [ ] Manually exercise the Architect, Lead Engineer, Implementation Engineer, and Code Reviewer agents on that project or change, one role at a time; note where each role or handoff needs clarification before running the full workflow.
- [ ] Use the complete staged process on a real project or meaningful change; refine its handoffs and safeguards from observed use.

## Improve quality from real use

- [ ] Add a small set of manual discovery eval cases and a review rubric after more assets and real examples exist.
- [ ] Review outcomes manually and refine the assets from demonstrated gaps.
- [ ] Consider an automated eval runner only after the cases and evaluation method are stable and repetitive.

## Expand the agent and skill library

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
