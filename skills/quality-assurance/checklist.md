# Quality Assurance Checklist

Use this checklist alongside `skill.md` for fast, repeatable reviews.

## Change Understanding

- Confirm the purpose of the change.
- Identify affected users, roles, or tenants.
- Identify affected routes, controllers, jobs, callbacks, views, and data flows.
- Confirm whether the change is user-facing, admin-facing, API-facing, or background-only.

## Functional Review

- Happy path works as intended.
- Invalid input is rejected cleanly.
- Empty states are handled.
- Create flow works where applicable.
- Edit flow works where applicable.
- View or detail flow works where applicable.
- Delete or destructive actions behave safely where applicable.
- Export flow works where applicable.
- Background jobs complete expected work where applicable.

## Regression Review

- Existing related behavior still works.
- Route names and controller actions remain consistent.
- Blade files, requests, services, and jobs still align with the module pattern.
- No unrelated module behavior appears to be affected.

## Validation and Authorization

- Validation exists for all untrusted input.
- Sensitive actions are authorized.
- Tenant checks exist where tenant-owned data is involved.
- Admin-only features are not exposed to lower-privilege users.
- Exports and reports are permission-protected.

## Security Analysis

- No missing validation paths were introduced.
- No missing authorization paths were introduced.
- No IDOR risk exists on record lookups or exports.
- No tenant data leakage path exists.
- No mass-assignment issue exists.
- No unsafe raw SQL or query interpolation exists.
- No XSS risk exists in Blade or rendered HTML.
- No CSRF-sensitive web flow was left unprotected.
- No unsafe file upload, download, or filesystem access was introduced.
- No unverified callback or webhook is trusted.
- No secrets, tokens, or credentials were exposed.
- No unsafe redirect or external request flow was introduced.

## Data and Integrity

- Database writes are correct and complete.
- Status transitions are explicit and valid.
- Duplicate callback or retry scenarios are handled safely where applicable.
- Migrations are safe and reversible where practical.
- Exports contain only intended data.

## Performance and Operations

- N+1 query risk was checked.
- Queries select only the required model data where practical instead of loading unnecessary columns.
- Expensive operations are queued where appropriate.
- Large lists use the existing DataTable pattern where appropriate.
- Logging and auditability are sufficient for important actions.
- Error handling is explicit for failure-prone flows.

## Testing

- Existing tests were checked.
- High-value missing tests were identified.
- Security-sensitive behavior has test coverage where practical.
- Regression-prone flows have test coverage where practical.

## Review Output

- Findings are ordered by severity.
- File references are included where available.
- Open questions are called out explicitly.
- Residual risks are listed.
- Final verdict is one of:
  - `ready`
  - `ready with follow-ups`
  - `not ready`
