---
name: payment-integrity
description: Payment workflow guardrails for Laravel applications, with M-Pesa-first defaults, callback verification, and durable payment state tracking.
version: 1.0.0
author: Caydeesoft Solutions
---

# Payment Integrity

## Purpose

Use this skill whenever a feature creates, verifies, retries, or reconciles
payments.

The objective is to prevent false-positive payment success and preserve a clear
audit trail.

---

## Activate When

Automatically activate this skill when the task involves:

- M-Pesa
- PayPal
- DPO
- checkout flows
- payment callbacks
- reconciliation
- invoices
- receipts
- payment retries

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Implement an M-Pesa payment flow safely.`
- `Review this callback handler for payment verification issues.`
- `Add retry-safe payment status handling.`
- `Make sure this checkout does not mark payments successful too early.`
- `Audit this payment integration for duplicate callback handling.`

---

## Rules

Prefer M-Pesa first unless the project or user requires another provider.

Store payment attempts, provider references, callbacks, receipts, and statuses.

Never mark a payment as successful until provider confirmation has been
verified.

Treat redirect responses and client-side success messages as provisional until
server-side verification completes.

Move provider communication and verification logic into services or jobs, not
controllers.

Record enough state to recover from duplicate callbacks, timeouts, and retry
scenarios safely.

---

## Review Checklist

Before finishing, verify:

- payment status transitions are explicit
- callbacks are validated
- duplicate confirmations are idempotent
- receipts and provider references are stored
- success is only set after verification
