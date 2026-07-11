# Accessibility Review Prompt

Review this implementation for accessibility issues.

Focus on:

- semantic HTML structure
- heading hierarchy
- form labels and input associations
- keyboard navigation
- focus visibility and focus order
- color contrast
- screen reader clarity
- accessible error messages
- button and link naming
- responsive accessibility issues

Check both functional issues and regressions.

When relevant, verify:

- color is not the only status indicator
- modals and dropdowns are keyboard accessible
- tables remain understandable to assistive technologies
- validation errors are announced clearly

Output format:

1. Findings first, ordered by severity.
2. File references where available.
3. Open questions or assumptions.
4. Residual risks.
5. Final verdict: `ready`, `ready with follow-ups`, or `not ready`.
