---
name: install-assets
description: Copy selected skills and Codex agent definitions from this repository into Codex user or project locations. Use when asked to install or refresh assets from this checkout.
---

# Install Assets

Install selected assets from this repository's current checkout into Codex's user-wide or project-local locations. This is a local copy workflow: do not fetch remote files, choose Git versions, or install assets from another source.

## Choose scope and assets

Confirm the requested scope before copying:

- **User scope:** skills go in `~/.agents/skills/`; Codex agents go in `~/.codex/agents/`.
- **Project scope:** ask for or identify the target project root; skills go in `<project>/.agents/skills/`; Codex agents go in `<project>/.codex/agents/`.

If the user has not selected assets, show the available skill directories under `skills/` and agent definitions under `agents/codex/`, then ask which ones to install. The install helper under `.agents/` is maintainer tooling and is not an installable asset. Do not copy the repository's root `AGENTS.md`.

Copy each selected skill directory in full, preserving its templates and supporting files. Copy each selected agent TOML file into the appropriate agents directory, preserving its filename. The source of truth is the current checkout; do not infer a release or version.

## Check destinations before writing

For every selected asset, inspect the destination first. A skill conflicts if its destination directory already exists; an agent conflicts if its destination TOML file already exists. Report the exact conflicts. If the user's request already explicitly authorizes overwriting existing destinations, proceed with those conflicts; otherwise ask before replacing anything.

Copy assets with no destination conflict. For conflicting assets, copy only after the user explicitly authorizes overwriting those assets, either in the current request or in response to the conflict report. If the user declines, leave those destinations untouched and continue with any non-conflicting selected assets.

Do not silently merge an existing skill directory with the source. If the user approves replacing a skill, replace its whole destination directory so files removed from the source do not linger. If a copy fails, report which assets were copied and which were not; do not claim a complete installation.

## Verify and report

After copying, verify that each destination contains the selected source files and that the copied files match the source. Report the scope, target path, installed assets, skipped conflicts, and any failures. Mention that Codex may need a new session to discover newly installed skills or agents.
