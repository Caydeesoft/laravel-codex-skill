---
name: tenant-safety
description: Tenant isolation and multitenancy guardrails for Laravel SaaS applications, including tenant scoping, authorization boundaries, and active-tenant resolution.
version: 1.0.0
author: Caydeesoft Solutions
---

# Tenant Safety

## Purpose

Use this skill whenever a feature touches tenant-owned data or could expose
records across tenants.

The objective is strict tenant isolation.

---

## Activate When

Automatically activate this skill when the task involves:

- tenant-owned models
- SaaS features
- admin impersonation
- account switching
- dashboards
- reports
- exports
- background jobs
- APIs returning customer data

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Make sure this feature is tenant-safe.`
- `Review this query for tenant data leakage.`
- `Add tenant scoping to this module.`
- `Audit this export for cross-tenant access risk.`
- `Check whether this queued job preserves tenant context.`

---

## Rules

Every tenant-owned model should have `tenant_id`.

Scope tenant-owned queries by the active tenant.

Never leak tenant data across:

- controllers
- policies
- services
- jobs
- exports
- notifications
- Blade views

Add tenant checks in policies and services.

Use middleware or the project's existing resolver to establish the active
tenant before business logic runs.

Be careful with queued jobs, scheduled tasks, cache keys, and signed URLs so
they remain tenant-aware.

---

## Review Checklist

Before finishing, verify:

- reads are tenant-scoped
- writes preserve tenant ownership
- authorization enforces tenant boundaries
- eager loaded relations cannot cross tenants
- background work has tenant context
