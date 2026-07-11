# Payment Integrity Examples

## Example Prompts

- `Implement a safe M-Pesa callback flow.`
- `Review this checkout for premature success handling.`
- `Audit this payment retry flow for duplicate callback issues.`
- `Move payment verification out of the controller.`

## Example Findings

- `Risk: the code marks the transaction successful on redirect return instead of waiting for server-side verification.`
- `Risk: duplicate callbacks can create inconsistent status history because the handler is not idempotent.`
- `Improvement: store provider reference, callback payload, and verification result before finalizing state.`
