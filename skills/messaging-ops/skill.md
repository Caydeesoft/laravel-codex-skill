---
name: messaging-ops
description: Operational guardrails for queued email, SMS, and WhatsApp messaging workflows with approval states, rate limiting, and auditable delivery status handling.
version: 1.0.0
author: Caydeesoft Solutions
---

# Messaging Ops

## Purpose

Use this skill when building or modifying email, SMS, WhatsApp, broadcast, or
bulk messaging flows.

The objective is safe, queue-driven, auditable delivery.

---

## Activate When

Automatically activate this skill when the task involves:

- SMS
- WhatsApp
- email campaigns
- reminders
- bulk notifications
- approval queues
- sending jobs
- delivery tracking

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Build a queued WhatsApp sending flow.`
- `Add approval and rejection states to bulk SMS sending.`
- `Review this messaging feature for retry and rate-limit safety.`
- `Move this email campaign flow out of the controller and into jobs.`
- `Add delivery status tracking for outbound notifications.`

---

## Rules

Queue all outgoing messages.

Track statuses such as:

- pending
- queued
- verifying
- approved
- rejected
- sending
- sent
- failed
- stopped

Support approval commands when the product requires them, including:

- `approve 254`
- `reject 254`
- `stop 254`

Never send bulk messages directly from controllers.

Use jobs, batches, and rate limits for outbound delivery.

Persist enough metadata to audit who approved, rejected, stopped, queued, and
sent a message.

---

## Review Checklist

Before finishing, verify:

- sending happens in jobs
- states are persisted consistently
- retries and failures are handled
- approval actions are authorized
- rate limiting exists for bulk delivery
