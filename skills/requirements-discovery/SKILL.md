---
name: requirements-discovery
description: Guide interactive discovery for a new project or meaningful change. Clarify goals and scope, capture functional and non-functional requirements, agree on domain terms, and prepare a reviewed handoff before implementation planning.
---

# Requirements Discovery

Use this process with the Discovery agent when a project or meaningful change needs its goals, scope, requirements, or domain language clarified. The goal is a shared, actionable understanding—not a premature design or implementation plan.

## Start with the project context

Read the target project's instructions and relevant documentation before asking questions. Look for its project requirements baseline, prior change specifications, glossary, and existing conventions. Treat approved project requirements as the shared baseline; do not silently replace or contradict them.

If the documentation structure is unclear, propose a small set of documents that fits the project and get agreement before creating or moving files.

## Discover and narrow the scope

Ask focused questions that respond to what the user has said. Prefer a short question at a time over a large questionnaire. Summarize understanding periodically so the user can correct it before details accumulate.

Clarify, as applicable:

- the problem, intended outcome, and who needs it;
- the boundary of this project or change, including what is out of scope;
- relevant systems, actors, data, dependencies, constraints, and operating context;
- how success will be recognized.

Make the working boundary explicit. Separate confirmed facts and decisions from assumptions and unanswered questions. Avoid prescribing a solution before the need and constraints are understood.

## Capture requirements

Record functional requirements as observable behavior. Add acceptance criteria and an appropriate verification method where they can be agreed. Keep feature-specific requirements linked to the full project requirements baseline; do not let a change specification become a competing project baseline.

Explore non-functional requirements during discovery when the context makes them relevant. Before handoff, review the following areas and record each as applicable, not applicable, or unresolved:

- performance and capacity;
- reliability, availability, and recovery;
- error handling and resilience;
- security and privacy;
- observability and operational needs;
- usability and accessibility;
- compatibility, data lifecycle, or compliance needs where relevant.

For applicable requirements, record a criterion and how it can be verified. Do not invent numeric thresholds. If a target is unknown, record the uncertainty as an assumption or open item. For a not-applicable area, record the user's agreed rationale instead of omitting it.

## Agree on domain terminology

Consult the target project's `docs/glossary.md` when it exists. When a word has a special or ambiguous meaning in this domain, ask the user what it means in context. You may suggest a definition, but only add or change a glossary entry after the user agrees.

Keep the glossary in the target project so later agents can consult it. If another agent's usage conflicts with an agreed definition, surface the conflict and ask for resolution; do not silently redefine the term.

## Track assumptions and open items

Write down assumptions that materially shape the requirements, including those accepted for the current scope. Do not disguise an unknown as an assumption.

For each open item, capture the decision or question, its impact, and whether it blocks handoff. A non-blocking item can pass to the Architect or a later requirements iteration only after the user agrees to defer it. Keep the item in the project requirements document if it is project-wide, or in the relevant feature/change specification if it is local to that change. Update it when resolved.

## Prepare the handoff

Before proposing document creation or updates, review the complete picture with the user:

- agreed problem, outcome, and bounded scope;
- functional requirements and acceptance criteria;
- the non-functional review, including rationale for not-applicable areas;
- visible assumptions and open items, with explicit agreement on any deferrals;
- glossary terms that were discussed or need an agreed update;
- how the change relates to existing project requirements.

Handoff is ready when the scope and terminology are agreed, requirements are sufficiently clear to plan, the non-functional review is complete, assumptions are recorded, and no blocking open items remain. Non-blocking open items may remain only with the user's explicit agreement.

Present the document changes you propose and wait for the user's agreement before writing them. Follow existing project conventions. If the project has no suitable convention, suggest one and ask before creating documents.

For an approved new project, establish its project requirements baseline and glossary as needed. For an approved change, update the authoritative project requirements with accepted new or changed requirements and prepare a feature/change specification that records the iteration, its scope, assumptions, acceptance criteria, verification intent, and agreed open items. Keep the feature specification as the change record and link it to the baseline rather than duplicating the full baseline.

Do not create the Architect's architecture decisions or work breakdown structure. Hand off the approved requirements, glossary, relevant assumptions, and agreed open items so the Architect can make those artifacts traceable to the requirements.
