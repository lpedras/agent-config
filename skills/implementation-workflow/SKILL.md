---
name: implementation-workflow
description: Implement one approved plan task, preserve project domain language, and require a clean baseline plus passing applicable build, lint, and test checks before handoff.
---

# Implementation Workflow

Use this skill as Implementation Engineer for an approved task from the Lead Engineer's plan. A task may be a small vertical slice across UI, backend, and other layers when that is the clearest unit of value and verification. This skill defines task execution and verification; it does not authorize scope or requirement changes, architecture decisions, integration sign-off, or PR creation.

## Establish task context and clean baseline

Read applicable project instructions, the assigned task and approved plan, linked system and component requirements, acceptance criteria, relevant ADRs and architecture records, and the project glossary. Confirm the task is approved and its scope and verification expectations are clear. Do not infer missing product behavior or decide architecture questions; return them to the Lead Engineer.

Inspect the repository's existing instructions, CI configuration, and established scripts to identify the required build, lint, and test checks. Run the applicable required checks before editing and record the commands and results. The task may start only if its required baseline checks pass. If any fail, do not begin implementation: report the exact failure and evidence to the Lead Engineer and wait for a clean baseline. Never reset, discard, or overwrite existing user changes to manufacture a clean state.

If the project has no defined required checks or the applicable checks are unclear, ask the Lead Engineer to establish them before implementation. Do not invent project commands or imply that unavailable checks passed.

## Preserve the domain and keep the design simple

Use the agreed glossary and existing domain concepts consistently in code, tests, and documentation. Do not introduce a new domain term, redefine an existing term, or change a bounded-context meaning silently. If the task reveals a missing or conflicting domain concept, pause affected work and ask the Lead Engineer to route it through Discovery for agreement.

Keep the domain model as simple as the approved behavior allows. Use domain-driven design concepts when they clarify language, boundaries, or behavior; do not add aggregates, services, repositories, layers, or other patterns by default. Apply SOLID principles where they improve cohesion, testability, and changeability. Avoid abstractions whose only purpose is hypothetical reuse. Follow approved architecture and project conventions.

## Develop from behavior to implementation

Use the `behavior-driven-development` skill to express the task's approved acceptance criteria as concrete examples. Examples clarify expected behavior; they do not amend requirements. If an example exposes ambiguity, return it to the Lead Engineer rather than choosing an interpretation.

Use the `test-driven-development` skill for code behavior that can be meaningfully tested. Add or update a focused test, observe the expected failure for new behavior when practical, implement the smallest change that passes, and refactor while keeping the checks green. Select the test level that best verifies the behavior in the project's architecture. Do not add brittle tests tied only to internal implementation details.

Run the narrowest relevant checks after each meaningful implementation step. A deliberate TDD red step may temporarily fail its newly added test; that is the only expected failure, and it must be made green before continuing. Other failing checks are defects to diagnose and resolve before proceeding.

## Verify before handoff

Before reporting completion, run every applicable required build, lint, and test check identified from the project instructions, CI, and established scripts. Include the project's defined final verification set, even if focused checks already passed. Record the exact commands and pass results.

Do not mark the task complete if any required check fails or could not be run. Fix failures within the approved task scope and rerun affected checks. If a failure cannot be resolved without scope or design changes, or the environment prevents a required check, stop and report the task as blocked with the command, output summary, and evidence. Do not suppress failures, weaken checks, or claim a clean result based on partial verification.

If a new requirement or architecture decision is needed, pause and return it through the Lead Engineer. Do not quietly expand the task to decide it. Hand back only after all task criteria and required checks pass, with a concise summary of changed files, requirement/task links, exact verification results, and any approved non-applicable checks. The Lead Engineer then performs integration verification and arranges independent Code Reviewer review.
