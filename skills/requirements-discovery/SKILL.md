---
name: requirements-discovery
description: Guide interactive discovery for a new project or meaningful change. Clarify goals and scope, capture functional and non-functional requirements, agree on domain terms, and prepare a reviewed handoff before implementation planning.
---

# Requirements Discovery

Use this process with the Discovery agent when a project or meaningful change needs its goals, scope, requirements, or domain language clarified. The goal is a shared, actionable understanding—not a premature design or implementation plan.

## Start with the project context

Read the target project's instructions and relevant documentation before asking questions. Look for its system-level requirements baseline, component requirements, prior change specifications, glossary, and existing conventions. System-level requirements are authoritative. Component requirements may refine or allocate them, but must not conflict with them. A component requirement must trace to one or more system-level requirements or to an approved system-level design decision (normally linked to its ADR).

Use the following structure when the project has no established convention. If a different structure already exists, preserve it and explain how it maps to these document roles. Get agreement before creating or moving files.

```text
docs/
  glossary.md
  requirements/
    README.md
    system-requirements.md
    components/
      <component-name>.md
    changes/
      <change-id>-<change-name>/
        requirements.md
```

`system-requirements.md` is the authoritative system-level baseline. Each component document contains component-specific requirements and their traceability to system requirements or approved design decisions. A change document records the discovery and approval history for one change; after approval, accepted requirements are incorporated into the system or component baseline, and the change document links to those baseline IDs rather than becoming a competing baseline. `requirements/README.md` explains local conventions and links the documents.

Use stable IDs such as `SR-001` for system-level requirements and `CR-<component>-001` for component requirements. A change proposal may use clearly marked provisional IDs; assign permanent IDs in the authoritative baseline when the requirement is approved.

## Discover and narrow the scope

Ask focused questions that respond to what the user has said. Prefer a short question at a time over a large questionnaire. Summarize understanding periodically so the user can correct it before details accumulate.

Clarify, as applicable:

- the problem, intended outcome, and who needs it;
- the boundary of this project or change, including what is out of scope;
- relevant systems, actors, data, dependencies, constraints, and operating context;
- how success will be recognized.

Make the working boundary explicit. Separate confirmed facts and decisions from assumptions and unanswered questions. Avoid prescribing a solution before the need and constraints are understood.

## Capture requirements

Write each agreed requirement as one uniquely identified, atomic, observable obligation. Use the normative word **shall** for binding requirements. A useful pattern is: `The <system or component> shall <observable behavior> <under stated conditions> <to a measurable criterion, when applicable>.` Identify the responsible system or component explicitly, define domain terms through the agreed glossary, and include conditions and measurable limits needed to remove ambiguity. Do not prescribe implementation unless an approved design decision constrains it.

Keep rationale, source/traceability, acceptance criteria, verification method, and status in separate fields from the normative statement. A requirement should be necessary, clear, singular, complete enough to interpret, feasible, consistent with its parent/source, and individually verifiable. Avoid vague or open-ended wording such as `as appropriate`, `etc.`, `and/or`, `user-friendly`, and `fast`; ask for a decision or record an open item when the needed precision is unknown. Do not invent thresholds. Use `should` only for an explicitly non-binding preference, `may` for permission, and `will` for a fact or declared intent; do not present those as binding requirements.

For every component requirement, record whether it derives from system-level requirement IDs or an approved system-level design decision, with a link to the decision record where applicable. Check that it does not contradict its source or any other system-level requirement. Keep feature-specific requirements linked to the affected system or component baseline; do not let a change specification become a competing baseline.

Use `templates/requirements-handoff.md` from this skill as the handoff structure. Copy and adapt it into the target project's agreed requirements location; do not leave project deliverables in this asset repository.

This guidance follows common requirements-engineering practice reflected in [ISO/IEC/IEEE 29148](https://www.iso.org/standard/72089.html) and NASA's [Systems Engineering Handbook, Appendix C](https://www.nasa.gov/reference/system-engineering-handbook-appendix/). It is a practical lightweight checklist, not a claim of full standards compliance.

Explore non-functional requirements during discovery when the context makes them relevant. Before handoff, review the following areas and record each as applicable, not applicable, or unresolved:

- performance and capacity;
- reliability, availability, and recovery;
- error handling and resilience;
- security and privacy;
- observability and operational needs;
- usability and accessibility;
- compatibility, data lifecycle, or compliance needs where relevant.

For applicable non-functional requirements, write atomic `shall` statements using the same quality checks as functional requirements, and record a criterion and how it can be verified. Do not invent numeric thresholds. If a target is unknown, record the uncertainty as an assumption or open item. For a not-applicable area, record the user's agreed rationale instead of omitting it.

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

For an approved new project, establish its system-level requirements baseline and glossary as needed. For an approved change, update the authoritative system or component baseline with accepted new or changed requirements and prepare a feature/change specification that records the iteration, its scope, assumptions, acceptance criteria, verification intent, and agreed open items. Keep the feature specification as the change record and link it to baseline requirement IDs rather than duplicating the full baseline. Assign permanent baseline IDs when requirements are accepted; use clearly marked provisional IDs in the reviewed change proposal if needed.

Do not create the Architect's architecture decisions or work breakdown structure. Hand off the approved requirements, glossary, relevant assumptions, and agreed open items so the Architect can make those artifacts traceable to the requirements.
