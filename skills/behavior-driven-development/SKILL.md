---
name: behavior-driven-development
description: Turn approved acceptance criteria into concrete, shared examples of system behavior without changing the agreed requirements or domain meaning.
---

# Behavior-Driven Development

Use this skill when planning or implementing a task with approved acceptance criteria. It helps express behavior in examples that product stakeholders, engineers, and tests can share. It does not replace requirements discovery or authorize new behavior.

## Start from approved intent

Read the approved requirements, task acceptance criteria, and domain glossary. Identify the actor or system, relevant starting context, action or event, and observable outcome for each behavior. Prefer examples that clarify a meaningful rule, boundary, exception, or failure path.

Write examples in the project's domain language. A `Given / When / Then` form is useful when it improves clarity, but use the project's established format when it is clearer. State observable outcomes rather than internal method calls or implementation structure. Keep examples specific enough to distinguish pass from fail; do not invent thresholds or domain rules.

## Resolve gaps instead of redefining behavior

Check that each example traces to an approved requirement or task criterion. Examples may make implicit cases explicit, but they must not broaden scope, conflict with a requirement, or silently define an ambiguous domain term. If expected behavior is unclear, record the question and return it to the Lead Engineer for Discovery follow-up.

Where the project has suitable acceptance-test tooling, make important examples executable through its established conventions. Otherwise, keep the examples concise in the task context or test descriptions and verify the behavior at the most appropriate test level. Do not force Gherkin or add a new testing framework solely to use this skill.

## Check the examples

Before implementation, confirm that examples:

- cover the relevant normal behavior and meaningful edge or error cases;
- have observable outcomes that can be verified;
- use glossary terms consistently;
- trace to approved requirements and do not introduce new scope.

Hand the examples to implementation and use them to guide tests and review. Update them only when the approved acceptance criteria change; route proposed behavior changes through the Lead Engineer.
