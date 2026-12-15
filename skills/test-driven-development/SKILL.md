---
name: test-driven-development
description: Use a focused red-green-refactor loop to implement behavior with tests that verify outcomes and preserve existing behavior.
---

# Test-Driven Development

Use this skill for code changes where automated tests can meaningfully verify behavior. Follow the target project's test conventions and use the smallest reliable test that exercises the relevant outcome.

## Confirm a passing starting point

Before changing code, identify and run the applicable project-required baseline build, lint, and test checks. Do not begin if any required check fails; report the failure to the Lead Engineer and wait for the baseline to be clean. Record the commands and results so new failures can be distinguished from the baseline.

## Red, green, refactor

1. Select one behavior example derived from an approved requirement or task acceptance criterion.
2. Add the smallest focused test that demonstrates the missing or incorrect behavior.
3. Run it and confirm that it fails for the expected reason. A failure from a broken test setup, unrelated behavior, or compilation issue is not a valid red result; diagnose it before proceeding.
4. Implement the smallest production change that makes the test pass. Run the focused test and relevant checks.
5. Refactor only while preserving behavior. Rerun affected checks and keep the suite green before moving to the next behavior.

Prefer tests of observable behavior at the level most appropriate to the architecture. Keep tests independent of internal details unless those details are themselves an explicit contract. Avoid test-only production abstractions, unnecessary mocks, and unrelated refactoring.

## Finish with a clean verification result

The expected red test is temporary. Before the task handoff, run the project's applicable required final build, lint, and test checks. Fix failures and rerun them; never report task completion with a required check failing or unrun. If verification is blocked, report the command, result, and blocker to the Lead Engineer. Do not weaken, skip, or suppress a required check to obtain a pass.

If the test exposes unclear requirements or an unapproved domain rule, pause and return the question through the Lead Engineer. Do not encode an assumption as if it were agreed behavior.
