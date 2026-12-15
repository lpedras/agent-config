# Requirements Handoff: <title>

> Copy this template into the target project's documentation after the user approves the proposed document changes. Remove instructional text and sections that do not apply, while retaining the non-functional review and recording not-applicable topics with an agreed rationale. For a change, this is a change record: link accepted requirements to their system or component baseline and do not duplicate the full baseline.

## Document control

- **Document type:** <system baseline | component baseline | change record>
- **Status:** <draft | reviewed | approved>
- **Owner:** <person or role, if agreed>
- **Date / revision:** <date or revision>
- **Related documents:** <links to requirements, glossary, change, ADRs, or other relevant sources>

## Purpose and scope

### Problem and intended outcome

<What problem is being addressed and what outcome is expected?>

### Stakeholders and users

<Who has needs or is affected?>

### Scope

- **In scope:** <bounded scope>
- **Out of scope:** <explicit exclusions>
- **Success evidence:** <how the outcome will be recognized>

## Context, constraints, and dependencies

<Relevant operating context, interfaces, data, dependencies, constraints, and existing decisions. Link approved design decisions; do not turn an undecided design choice into a requirement.>

## Requirements

Write one binding obligation per uniquely identified statement. Use `shall` for binding requirements. A useful pattern is: `The <system or component> shall <observable behavior> <under stated conditions> <to a measurable criterion, when applicable>.` Keep rationale and verification details outside the requirement statement. Avoid vague terms and do not invent missing thresholds.

| ID | Normative requirement (`shall` statement) | Source / traceability | Rationale | Acceptance criteria | Verification method | Status |
|---|---|---|---|---|---|---|
| <SR-001 / CR-<component>-001 / provisional ID> | The <system or component> shall <one observable obligation and conditions>. | <parent system requirement ID(s), or approved design decision/ADR link> | <why needed> | <observable pass condition> | <test, analysis, inspection, or demonstration> | <proposed / agreed / deferred> |

### Requirement quality review

- [ ] Each requirement is necessary and within this document's level and scope.
- [ ] Each statement is atomic, clear, complete enough to interpret, and uses agreed terms.
- [ ] Each statement is feasible and individually verifiable.
- [ ] Each component requirement traces to system-level requirement(s) or an approved system-level design decision.
- [ ] Component requirements do not conflict with system-level requirements or their source decisions.
- [ ] Requirement statements do not hide rationale, design, assumptions, or unresolved values.

## Non-functional requirements review

For every area, record applicable requirements, or mark it not applicable with the user's agreed rationale, or unresolved with an open-item reference. Do not omit an area without recording its disposition.

| Area | Disposition (`applicable` / `not applicable` / `unresolved`) | Requirement IDs or agreed rationale / open item |
|---|---|---|
| Performance and capacity | <...> | <...> |
| Reliability, availability, and recovery | <...> | <...> |
| Error handling and resilience | <...> | <...> |
| Security and privacy | <...> | <...> |
| Observability and operations | <...> | <...> |
| Usability and accessibility | <...> | <...> |
| Compatibility, data lifecycle, and compliance | <...> | <...> |

## Assumptions

| ID | Assumption | Impact if false | Confirmation / disposition |
|---|---|---|---|
| A-001 | <explicit assumption, not an unknown presented as fact> | <impact> | <agreed for this scope / needs confirmation> |

## Open items

| ID | Question or decision | Impact | Blocks handoff? | Agreed deferral / revisit point |
|---|---|---|---|---|
| OI-001 | <specific unresolved question> | <affected scope or requirements> | <yes / no> | <only if user agrees to defer> |

## Glossary changes

| Term | Proposed or agreed definition | Status |
|---|---|---|
| <term> | <definition agreed with the user> | <proposed / agreed / no change> |

## Change record and baseline updates

> For a change record, summarize the change and identify baseline updates. After approval, accepted requirements become part of the relevant system or component baseline. Keep this record as the history of the change and link to permanent baseline IDs.

- **Change summary:** <what is changing and why>
- **Affected system requirements:** <IDs and links, or none>
- **Affected component requirements:** <IDs and links, or none>
- **Requirements to add, change, or retire:** <provisional IDs and intended baseline action>
- **Related design decisions:** <approved ADR links or none>

## Handoff

- **Discovery disposition:** <ready for architecture/planning | not ready>
- **Blocking items resolved:** <yes/no and details>
- **Deferred items explicitly accepted:** <IDs or none>
- **Glossary updates approved:** <path and terms, or none>
- **Documents proposed for creation/update:** <paths and purpose>
- **User review / approval:** <date and scope of approval, when recorded>
- **Next responsibility:** Architect or other agreed role to assess design decisions and work breakdown; discovery does not create these artifacts.
