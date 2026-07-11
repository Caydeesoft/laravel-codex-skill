---
name: testing
description: Testing skill for designing, writing, reviewing, and improving automated tests in Laravel and general application code, with explicit rules for exception creation and exception-only logging.
version: 1.0.0
author: Caydeesoft Solutions
---

# Testing

## Purpose

Use this skill whenever creating, reviewing, fixing, or expanding automated
tests.

The objective is reliable test coverage, predictable failure diagnosis, and
clean production code that does not depend on noisy logging.

---

## Activate When

Automatically activate this skill whenever the task involves:

- writing tests
- fixing failing tests
- improving test coverage
- feature tests
- unit tests
- regression tests
- validation tests
- authorization tests
- tenant safety tests
- exception handling tests

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Write tests for this feature.`
- `Add missing regression coverage for this bug.`
- `Review these tests for gaps and bad patterns.`
- `Add validation and authorization tests for this module.`
- `Test this exception flow and remove noisy logging.`

---

## Objectives

Your objectives are:

1. Cover the highest-risk behavior first.
2. Verify happy paths and failure paths.
3. Keep tests focused, readable, and deterministic.
4. Ensure exception paths are explicit and testable.
5. Avoid production logging except in exception scenarios.

---

## Testing Rules

Prefer feature tests for business flows and user-visible behavior.

Use unit tests for narrow pure logic that benefits from isolated verification.

Cover at least where relevant:

- happy path behavior
- invalid input
- authorization failure
- exception or failure paths
- tenant boundary enforcement
- regression-prone branches

Tests should:

- have clear names
- assert meaningful behavior
- avoid unnecessary setup
- avoid testing framework internals
- remain deterministic

---

## Logging and Exceptions

Logging should only occur in exception scenarios.

Do not add routine informational logging to normal success paths unless the
project already requires a specific audited event.

Prefer explicit exception creation when an operation fails in a meaningful or
recoverable way.

For Laravel projects:

- create custom exceptions in `app/Exceptions` when a failure deserves a clear domain-specific type
- test that exceptions are thrown or handled correctly
- test rendered responses or status codes for exception paths where relevant
- log inside exception handling paths, not normal control flow
- avoid using logs as a substitute for tests

If logging is present in ordinary flow, treat it as a maintainability or noise
risk unless there is a strong operational reason.

---

## Laravel Testing Checks

For Laravel applications, verify as applicable:

- Form Request validation is covered
- Policies or authorization rules are covered
- queued jobs are asserted where relevant
- database state changes are asserted
- exceptions are asserted explicitly
- tenant scoping is covered
- only required data is loaded where the test exercises performance-sensitive flows

Prefer Pest or the project's current testing style when already established.

---

## Output

When using this skill, provide:

1. What was tested or what still needs coverage.
2. Key gaps or findings.
3. Exception and logging observations.
4. Any tests not run.
