# Payment Integrity Checklist

- Confirm payment success is never trusted before verification.
- Persist payment attempts, references, callbacks, receipts, and statuses.
- Verify callbacks or webhooks before mutating final state.
- Ensure duplicate callbacks are idempotent.
- Keep provider communication out of controllers.
- Queue reconciliation or long-running verification work where appropriate.
- Confirm retry and timeout behavior is explicit.
- Check auditability of payment state transitions.
- Verify tenant or account scoping where applicable.
- Ensure failed and pending states are distinguishable.
