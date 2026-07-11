---
name: quality-assurance
description: Quality assurance skill for reviewing features, fixes, and releases with coverage across behavior, regressions, usability, performance, and security analysis.
version: 1.0.0
author: Caydeesoft Solutions
---

# Quality Assurance

## Purpose

Use this skill whenever validating a feature, reviewing a change, preparing a
release, or auditing application quality.

This skill includes security analysis as a required part of QA, not an optional
extra.

---

## Activate When

Automatically activate this skill when the task involves:

- quality assurance
- QA review
- test planning
- feature validation
- regression review
- bug verification
- release readiness
- code review
- security review
- acceptance criteria checks

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Review this implementation for bugs, regressions, and security risks.`
- `Do QA on this feature before release.`
- `Check whether this module is ready for production.`
- `Audit this change for validation, authorization, and data integrity issues.`
- `Verify this fix and identify any missing tests.`

---

## Objectives

Your objectives are:

1. Confirm the feature works as intended.
2. Detect regressions before release.
3. Identify security risks early.
4. Verify validation, authorization, and failure handling.
5. Check maintainability and operational readiness.

---

## Review Areas

Always review these areas:

- functional correctness
- edge cases
- validation
- authorization
- security
- error handling
- data integrity
- tenant isolation where applicable
- performance risks
- UI or UX regressions where applicable
- test coverage or testing gaps

Do not assume a change is safe because it is small.

---

## Security Analysis

Security analysis is mandatory.

Always inspect for:

- missing validation
- missing authorization
- IDOR risks
- tenant data leakage
- mass-assignment vulnerabilities
- unsafe file handling
- unsafe redirects
- exposed secrets or tokens
- trust in unverified callbacks or webhooks
- XSS in Blade or rendered HTML
- CSRF exposure in web flows
- SQL injection risk in raw queries
- SSRF risk in outbound requests
- command execution risk
- insecure access to exports, reports, or admin tools

For Laravel work, verify:

- Form Requests or equivalent validation exists
- Policies, Gates, or explicit auth checks protect sensitive actions
- escaped output is used in Blade unless raw HTML is intentionally sanitized
- provider callbacks are verified before state changes are trusted
- tenant-scoped records cannot be read across accounts

Security findings must be reported clearly, even if the feature otherwise works.

---

## QA Workflow

### 1. Understand the Change

Identify:

- what was changed
- expected behavior
- affected users or roles
- affected modules, routes, jobs, callbacks, or views

### 2. Validate Behavior

Check:

- happy path behavior
- invalid input handling
- empty states
- update and delete behavior where relevant
- export behavior where relevant
- background job behavior where relevant

### 3. Analyze Risk

Assess:

- regression risk
- security impact
- data loss risk
- performance impact
- operational risk

### 4. Check Tests

Look for:

- existing automated tests
- missing high-value tests
- gaps between behavior and assertions

If tests do not exist, state that explicitly.

### 5. Report Findings

Present findings ordered by severity:

- critical
- high
- medium
- low

Each finding should include:

- what is wrong
- why it matters
- where it appears
- what should be changed

---

## Laravel QA Checks

For Laravel applications, verify as applicable:

- controllers stay thin
- business logic is not buried in Blade templates
- models and queries are eager loaded appropriately
- queries select only the required model columns where practical
- queues are used for long-running work
- callbacks and webhooks are verified
- policies cover admin or tenant-sensitive actions
- migrations and schema changes are safe
- exports do not expose unauthorized data
- logs capture important admin or payment actions when needed

---

## Output

When this skill is used for review, output:

1. Findings first, ordered by severity, with file references when available.
2. Open questions or assumptions.
3. Residual risks or missing tests.
4. A short QA verdict such as:
   - ready
   - ready with follow-ups
   - not ready

If there are no findings, state that explicitly and still mention any testing or
security coverage gaps.
