# Laravel Architect Examples

## Example Prompts

- `Build this Laravel feature using the existing project conventions.`
- `Review this controller and service for architectural issues.`
- `Add validation, authorization, and tenant safety to this module.`
- `Optimize this Eloquent query and fix any structural problems.`
- `Create tests and custom exceptions for this workflow and remove normal-path logging.`
- `Move these hardcoded business settings into config/custom.php or config/settings.php.`

## Example Recommendations

- `Move the payment verification logic out of the controller into a dedicated service and queue the callback reconciliation.`
- `Replace per-row relation loading with eager loading and constrain the selected columns.`
- `Use a Form Request and Policy instead of inline validation and authorization in the controller action.`
- `Introduce a custom exception in app/Exceptions and log only when that exception is handled or reported.`
