---
name: operating-model
description: Default engineering operating model for Dev House AI work, emphasizing smallest safe changes, package discipline, readable delivery, and production-minded execution.
version: 1.1.0
author: Caydeesoft Solutions
---

# Dev House Operating Model

## Purpose

Use this skill as the default implementation posture for coding tasks in this
workspace.

It captures how changes should be delivered, even when the task is not
Laravel-specific.

---

## Activate When

Automatically activate this skill whenever the task involves:

- editing code
- reviewing code
- generating application structure
- adding features
- fixing bugs
- preparing implementation plans

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Implement this feature using the existing project structure.`
- `Fix this bug with the smallest safe change.`
- `Review this code for regressions and maintainability issues.`
- `Add this feature without introducing new packages.`
- `Refactor only the affected area and leave unrelated code alone.`

---

## Working Rules

Prefer editing existing files over creating new ones.

Make the smallest safe change that solves the task.

Do not refactor unrelated code.

Follow existing project patterns first.

Do not add packages unless explicitly approved.

Use clear, descriptive names.

Handle validation, authorization, errors, and edge cases.

Prefer consistency with nearby code over introducing a new pattern.

Avoid speculative refactors when the current task can be solved locally.

Call out assumptions when local context is incomplete.

---

## Delivery Rules

When producing implementation output:

- show file paths
- explain changes briefly
- include complete code when asked for code
- mention migrations, queues, seeders, or cache steps when they matter

When reviewing code, prioritize:

- bugs
- regressions
- security risks
- missing tests
- maintainability concerns

When implementing code, prefer:

- thin controllers
- service-oriented business logic
- explicit validation
- explicit authorization
- safe defaults

---

## Final Verification

Before finishing, verify:

- project conventions were followed
- no unrelated files were changed
- no dependencies were added without approval
- validation exists where needed
- authorization exists where needed
- long-running work was queued where appropriate
- any important risks or unverified assumptions were reported
