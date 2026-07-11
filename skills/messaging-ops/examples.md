# Messaging Ops Examples

## Example Prompts

- `Build a queued WhatsApp campaign workflow.`
- `Add approval states to this SMS broadcast module.`
- `Review this email campaign flow for retry and rate-limit safety.`
- `Move this controller-based sending flow into jobs.`

## Example Findings

- `Risk: the controller dispatches provider calls directly instead of queuing them, which increases timeout and retry risk.`
- `Risk: approval actions are not authorized, so any authenticated user could approve a bulk send.`
- `Improvement: persist a clear status transition from pending to approved to queued to sent.`
