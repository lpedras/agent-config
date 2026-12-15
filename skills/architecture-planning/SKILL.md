---
name: architecture-planning
description: Derive architecture decisions and a requirement-linked, verification-aware work breakdown from an approved project or feature spec before detailed implementation planning.
---

# Architecture Planning

Use this skill after Discovery has produced an approved spec and before the Lead Engineer creates implementation tasks. The output is a concise architecture handoff, not a detailed task plan or implementation.

## Establish the baseline

Read applicable project instructions, the approved spec, system-level and component requirements, glossary, current architecture records, and relevant ADRs. Reuse project conventions and authoritative documents. Do not copy entire baselines into the change artifacts.

Check requirement scope and traceability. System-level requirements are authoritative. Component requirements may refine or allocate them but must trace to system-level requirements or approved system-level design decisions and may not conflict. If requirements are ambiguous, conflicting, or insufficient to make a sound architectural decision, identify the specific issue and return it to Discovery; do not make a product decision on the user's behalf.

## Analyze architecture needs

Identify only the architecture concerns that materially affect the approved scope: system boundaries, key components and interfaces, data ownership/flow, dependencies, security/privacy boundaries, reliability, performance, operations, migrations, and integration risks as relevant.

Use existing architecture where it meets the requirements. Compare alternatives when a consequential choice remains. Explain the decision, rationale, trade-offs, constraints, and affected requirement IDs. Record durable decisions as ADRs when they change or establish an important system direction; follow the project's ADR format. Do not create an ADR for routine implementation choices.

## Create the high-level WBS

Create or update `docs/changes/<change-id>-<title>/wbs.md`, unless the project has an equivalent established location. Use this skill's `templates/wbs.md` as the concise handoff structure, adapting it to project conventions. Keep it at milestone/work-package level so the Lead Engineer can derive small implementation tasks without redoing the architecture analysis.

Organize milestones around demonstrable outcomes and, where practical, progressively usable slices. For every milestone record:

- ID and concise outcome/value;
- requirement IDs covered;
- verification approach and observable completion evidence;
- dependencies and material risks.

Ensure every in-scope requirement maps to one or more milestones and each milestone has a verification approach. Identify cross-cutting work (for example data migration, security, observability, or rollout) when the requirements or architecture make it relevant. Do not invent requirements or numeric targets.

## Review and handoff

Before handoff, check that:

- architecture decisions are consistent with approved requirements and existing decisions, or conflicts are explicitly escalated;
- each in-scope requirement is covered by a milestone or has an agreed disposition;
- every milestone has verification intent and completion evidence;
- sequencing dependencies and significant risks are visible;
- the WBS does not prescribe detailed implementation tasks owned by the Lead Engineer.

Present consequential decisions and the WBS for the user's review. Do not treat silence as approval. After approval, update current architecture records and ADRs as appropriate, preserving project conventions. Hand off the spec, relevant requirements and glossary links, ADRs, and WBS to the Lead Engineer. Summarize only artifact links, decisions, open items, and coverage gaps.

If the change does not require an architecture decision, state that briefly and focus the handoff on the requirement-linked WBS. Do not create empty architecture documents or ADRs.
