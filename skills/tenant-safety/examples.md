# Tenant Safety Examples

## Example Prompts

- `Audit this module for cross-tenant leakage.`
- `Add tenant scoping to this reporting feature.`
- `Review this export for tenant safety issues.`
- `Check whether this queued job preserves tenant context.`

## Example Findings

- `High: the export query is filtered by organization id in the controller but the background job reloads records without tenant scope.`
- `Medium: the eager loaded relation is not constrained and can expose records from another tenant.`
- `Improvement: enforce tenant checks in the policy and service layer, not only in the controller.`
