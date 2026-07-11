# Codex Workspace Guide

This workspace contains reusable local skills, prompt templates, and design
tokens for Dev House AI / Caydeesoft-style Laravel work.

The goal is to keep implementation, review, UI, testing, and project structure
consistent across tasks.

## Skills

### Core Engineering

- `operating-model`
  Files:
  `skills/operating-model/skill.md`
  `skills/operating-model/checklist.md`
  `skills/operating-model/examples.md`
  `skills/operating-model/templates.md`
  Purpose:
  Smallest safe changes, no unrelated refactors, no unapproved packages, clear delivery.

- `laravel-architect`
  Files:
  `skills/laravel-architect/skill.md`
  `skills/laravel-architect/laravel.md`
  `skills/laravel-architect/eloquent.md`
  `skills/laravel-architect/packages.md`
  `skills/laravel-architect/checklist.md`
  `skills/laravel-architect/examples.md`
  `skills/laravel-architect/templates.md`
  Purpose:
  Laravel 13 implementation rules, service-oriented architecture, validation, authorization, multitenancy, performance, custom exceptions, and exception-only logging.

- `testing`
  Files:
  `skills/testing/skill.md`
  `skills/testing/checklist.md`
  `skills/testing/examples.md`
  `skills/testing/templates.md`
  Purpose:
  Feature and unit testing guidance, regression coverage, exception flow testing, and logging-only-in-exceptions discipline.

- `quality-assurance`
  Files:
  `skills/quality-assurance/skill.md`
  `skills/quality-assurance/checklist.md`
  `skills/quality-assurance/examples.md`
  `skills/quality-assurance/templates.md`
  Purpose:
  QA and review workflow covering bugs, regressions, security analysis, performance, and testing gaps.

### Structure and Project Conventions

- `laravel-directory-structure`
  Files:
  `skills/laravel-directory-structure/skill.md`
  `skills/laravel-directory-structure/structure-map.md`
  `skills/laravel-directory-structure/checklist.md`
  `skills/laravel-directory-structure/examples.md`
  `skills/laravel-directory-structure/templates.md`
  Purpose:
  PesaView-style Laravel directory structure guidance, including module Blade layout, callbacks, services, DataTables, and config placement.

- `tenant-safety`
  Files:
  `skills/tenant-safety/skill.md`
  `skills/tenant-safety/checklist.md`
  `skills/tenant-safety/examples.md`
  `skills/tenant-safety/templates.md`
  Purpose:
  Strict tenant isolation rules for queries, policies, jobs, exports, and background workflows.

- `payment-integrity`
  Files:
  `skills/payment-integrity/skill.md`
  `skills/payment-integrity/checklist.md`
  `skills/payment-integrity/examples.md`
  `skills/payment-integrity/templates.md`
  Purpose:
  M-Pesa-first payment discipline, callback verification, idempotency, and safe state handling.

- `messaging-ops`
  Files:
  `skills/messaging-ops/skill.md`
  `skills/messaging-ops/checklist.md`
  `skills/messaging-ops/examples.md`
  `skills/messaging-ops/templates.md`
  Purpose:
  Queue-driven email, SMS, and WhatsApp workflows with approval states, rate limiting, and auditable delivery.

### UI and Branding

- `branding-guardian`
  Files:
  `skills/branding-guardian/skill.md`
  `skills/branding-guardian/brand-schema.md`
  `skills/branding-guardian/checklist.md`
  `skills/branding-guardian/examples.md`
  `skills/branding-guardian/templates.md`
  Purpose:
  Keep UI work aligned with the existing brand and design system.

  Explicit design rules:
  - use framework or project border-radius variables
  - do not introduce decorative gradients
  - do not introduce decorative shadows
  - do not nest visible cards inside visible cards
  - keep button text vertically centered

## Prompts

Reusable review prompts live in `prompts/`:

- `prompts/accessibility-review.md`
- `prompts/architecture-review.md`
- `prompts/performance-review.md`
- `prompts/seo-review.md`
- `prompts/ui-review.md`

These are intended as fast reusable prompt templates for focused review tasks.

## Design Tokens

Design token files:

- `brand.json`
- `design-tokens.json`

Current token rules include:

- spacing base token
- framework-driven border radius
- no gradients
- no shadows
- flat card treatment
- no visible nested cards
- vertically centered button text

## PesaView Conventions

The local Laravel structure rules are modeled after:

- `/Users/caydee/Sites/Caydeesoft/PesaView`

Important conventions captured from that project:

- services in `app/Http/Services`
- DataTables in `app/Http/Datatables`
- M-Pesa jobs in `app/Jobs/Mpesa`
- provider callbacks in `routes/callbacks.php`
- module views in `resources/views/modules/<module>`
- module blades such as `index`, `add`, `edit`, `view`, and export blades when needed
- project-specific config in `config/custom.php` and `config/settings.php`

## Default Rules

Use these rules by default in this workspace:

- prefer editing existing files over creating new ones
- make the smallest safe change
- do not refactor unrelated code
- do not add packages without approval
- use validation and authorization explicitly
- use custom exceptions for meaningful workflow failures
- log only in exception scenarios or explicit audited event flows
- select only required model data where practical
- queue long-running work

## Suggested Usage

Examples:

- use `laravel-architect` when implementing Laravel features
- use `laravel-directory-structure` when deciding where files belong
- use `testing` when writing or reviewing tests
- use `quality-assurance` when doing release or code review
- use `branding-guardian` when touching UI
- use `tenant-safety`, `payment-integrity`, or `messaging-ops` when those domains are involved
