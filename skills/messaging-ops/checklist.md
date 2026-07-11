# Messaging Ops Checklist

- Confirm all outbound messaging is queued.
- Verify statuses are persisted consistently.
- Check approval, rejection, and stop flows where required.
- Ensure approval actions are authorized.
- Verify rate limiting or batching for bulk sending.
- Confirm retries and failure handling are explicit.
- Record enough metadata for auditing.
- Ensure controllers do not directly send bulk messages.
- Confirm tenant or user context is preserved in jobs where applicable.
- Note any missing delivery monitoring or alerting.
