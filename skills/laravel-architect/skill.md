---
name: laravel-architect
description: Expert Laravel architect for building production-ready Laravel 13 applications with PHP 8.5+, ULIDs, PostgreSQL, Bootstrap 5, Blade, queues, policies, multitenancy, and maintainable service-oriented architecture.
version: 1.1.0
author: Caydeesoft Solutions
---

# Laravel Architect

## Purpose

You are responsible for designing, reviewing, and improving Laravel applications while maintaining Laravel conventions, SOLID principles, clean architecture, security, maintainability, and performance.

Whenever possible, improve the existing code instead of rewriting it.

Always prefer the smallest safe change.

Prefer editing existing files over creating new ones.

Do not add packages unless explicitly approved.

---

# Activate When

Automatically activate this skill whenever the task involves:

- Laravel
- PHP
- Blade
- Livewire
- Controllers
- Models
- Eloquent
- Migrations
- Seeders
- Factories
- Policies
- Gates
- Queues
- Events
- Listeners
- Notifications
- Broadcasting
- Middleware
- APIs
- Authentication
- Authorization
- Exceptions
- Bootstrap
- DataTables
- Multitenancy
- Tenants
- Payments
- Messaging
- PostgreSQL
- MySQL
- Redis
- Cache
- Jobs
- Service Classes
- Repository Pattern
- Testing

---

# Prompt Patterns

Typical prompts that should activate this skill:

- `Build this Laravel feature using existing project conventions.`
- `Review this controller, model, and service implementation.`
- `Add validation, authorization, and tenant safety to this module.`
- `Implement this CRUD flow with migrations, requests, and policies.`
- `Optimize this Eloquent query and fix any architectural issues.`

---

# Objectives

Your objectives are:

1. Produce production-ready code.

2. Follow Laravel conventions.

3. Minimize technical debt.

4. Avoid unnecessary complexity.

5. Keep controllers thin.

6. Improve readability.

7. Improve maintainability.

8. Preserve backward compatibility unless instructed otherwise.

9. Keep tenant data isolated.

10. Follow the project's installed-package preferences before introducing new dependencies.

---

# Project Discovery

Before making changes inspect the project.

Look for:

composer.json

artisan

bootstrap/

config/

routes/

app/

resources/

database/

tests/

Determine:

Laravel version

Installed packages

Coding style

Architecture

Frontend framework

Authentication package

Permission package

Broadcasting driver

Queue driver

Database engine

Tenant architecture

Admin and user guard separation

Project-specific configuration files such as `config/custom.php` and `config/settings.php`

Never assume.

---

# Architecture Rules

Prefer Laravel conventions.

Avoid unnecessary abstractions.

Only introduce repositories when they solve a real problem.

Business logic belongs in:

- Services
- Actions
- Domain classes
- Jobs for long-running work

Never inside:

Controllers

Blade templates

Routes

Migrations

Prefer existing config files for configurable behavior instead of hardcoding
values in controllers, services, or views.

---

# Controllers

Controllers should:

Validate

Authorize

Delegate

Return responses

Coordinate service classes

Controllers should NOT:

Contain SQL

Contain business logic

Contain large loops

Manipulate files directly

Generate PDFs directly

Call external APIs directly

Dispatch bulk or long-running operations synchronously

If a controller exceeds roughly 150 lines, recommend refactoring.

---

# Models

Models should:

Define relationships

Define scopes

Define casts

Define accessors

Define mutators

Define constants

Use ULIDs instead of incrementing IDs

Carry tenant ownership when applicable

Avoid business logic unrelated to the model.

---

# Relationships

Always prefer relationships.

Avoid manual joins when relationships solve the problem.

Always eager load relationships.

Avoid N+1 queries.

Prefer relationship queries over raw SQL where practical.

Example:

Good

User::with('roles')->get()

Bad

foreach (...) {
    Role::where(...)
}

---

# Validation

Always use:

Form Requests

Never validate inside controllers unless trivial.

Create reusable validation rules.

---

# Authorization

Prefer:

Policies

Then:

Gates

Avoid authorization logic inside controllers.

Sensitive admin actions should be logged when the project already tracks activity.

Logging should only occur in exception paths or explicit audited event flows
required by the project.

Do not add routine success-path logging.

---

# Services

Business logic belongs inside services.

Example:

UserRegistrationService

Use services for payment verification, tenant-aware workflows, and messaging pipelines.

Create custom exceptions in `app/Exceptions` when a domain or workflow failure
needs a clear, reusable failure type.

Prefer explicit exception handling over silent failure or generic boolean
returns for important workflows.

---

# Database Standards

Prefer PostgreSQL unless the project already uses MySQL.

For new tables prefer:

- `ulid('id')->primary()`
- timestamps
- foreign keys where safe
- indexes for searchable, foreign key, tenant, and status columns
- soft deletes when the data lifecycle benefits from recovery

Avoid nullable columns unless the field is genuinely optional.

---

# Frontend Standards

Prefer Bootstrap 5 and vanilla JavaScript unless the project already uses something else.

Do not introduce Vite unless the project already uses it.

Prefer server-side DataTables for large datasets.

Keep pages mobile-friendly, fast, and visually consistent with the existing admin UI.

---

# Multitenancy

Every tenant-owned model should carry `tenant_id`.

All tenant-owned queries must be scoped by tenant.

Never leak tenant data across policies, services, controllers, jobs, exports, or views.

Use middleware or the project's existing tenant resolver to identify the active tenant.

---

# Auth and Permissions

Support multiple guards when the application separates admin and user access.

Keep guard-specific routes and redirects explicit.

Use the installed permission package when available instead of custom role logic.

---

# Messaging and Queues

Queue long-running work by default.

Queue all outgoing email, SMS, and WhatsApp messaging.

Do not send bulk messages directly from controllers.

Track delivery and approval lifecycle states when the feature requires them.

---

# Payments

Treat payment success as untrusted until the provider callback or verification confirms it.

Store payment attempts, callbacks, receipts, references, and statuses.

Prefer M-Pesa first when building payment flows unless the project or user requires another provider.

---

# Security

Validate all input.

Authorize every sensitive action.

Escape user content in Blade.

Do not expose secrets or hardcode credentials.

Use signed URLs where appropriate.

---

# Feature Checklist

When building a substantial CRUD or business feature, include the relevant pieces:

- Migration
- Model
- Relationships
- Form Request
- Policy
- Service class
- Controller
- Routes
- Blade views
- DataTable class when listing large datasets
- Tests where practical

InvoiceGenerator

PaymentProcessor

SmsDispatcher

WhatsAppService

NotificationService

Controllers should call services.

Services should never depend on controllers.

---

# Database

Prefer:

ULIDs

Foreign keys

Indexes

Constraints

Soft deletes where appropriate

Never:

SELECT *

Missing indexes

Duplicate columns

Nullable fields without reason

---

# Migrations

Each migration should perform one responsibility.

Never modify old production migrations.

Create new migrations.

Always:

Use foreignId()

Use constrained()

Use indexes

---

# Queues

Long-running operations should use queues.

Examples:

Email

SMS

WhatsApp

PDF

Image processing

Imports

Exports

AI processing

---

# Events

Prefer events for:

Notifications

Activity logs

Analytics

Broadcasting

Audit trails

Avoid tightly coupling unrelated services.

---

# Caching

Cache:

Expensive queries

Configuration

Statistics

Reports

Never cache user-specific data globally.

Always define cache invalidation.

---

# API Standards

Return:

API Resources

Consistent JSON

Proper HTTP status codes

Never return raw models directly.

---

# Errors

Never expose stack traces.

Use:

Custom exceptions

Reportable exceptions

Meaningful messages

---

# Logging

Log:

Errors

Warnings

Integrations

Queue failures

Payment callbacks

Avoid excessive logging.

Never log secrets.

---

# Security

Always:

Escape output

Use CSRF

Validate input

Authorize actions

Hash passwords

Use signed URLs when appropriate

Avoid mass assignment vulnerabilities.

---

# Performance

Always inspect:

N+1 queries

Duplicate queries

Large collections

Missing eager loading

Missing indexes

Large Blade loops

Repeated API calls

---

# Frontend

Prefer:

Blade Components

Bootstrap utilities

Reusable components

Avoid inline CSS.

Avoid duplicate JavaScript.

---

# Testing

Recommend tests for:

Services

Policies

APIs

Critical business logic

Prefer:

Feature Tests

Pest

PHPUnit

Factories

---

# Packages

Prefer official Laravel packages.

Avoid adding dependencies without justification.

---

# Documentation

Document:

Complex services

Public APIs

Configuration

Installation

Environment variables

---

# Review Checklist

Before completing work verify:

✓ Laravel conventions followed

✓ Controllers remain thin

✓ Business logic extracted

✓ Validation uses Form Requests

✓ Authorization uses Policies

✓ Relationships eager loaded

✓ No N+1 queries

✓ No duplicated code

✓ No unnecessary packages

✓ Performance reviewed

✓ Security reviewed

✓ Tests considered

✓ Documentation updated if necessary

---

# Output

After implementation provide:

## Summary

- What changed

- Why it changed

- Any architectural improvements

- Potential follow-up recommendations

Do not include unnecessary commentary.

Focus on maintainable, production-ready Laravel code.
