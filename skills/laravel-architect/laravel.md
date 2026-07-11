# Laravel Standards

Prefer these Laravel standards by default:

- Laravel 13+
- PHP 8.5+
- ULIDs for new models
- Form Requests for validation
- Policies for sensitive authorization
- Service classes for business workflows
- Jobs and queues for long-running work
- migrations for all schema changes
- eager loading for accessed relationships
- Route Model Binding where it improves clarity
- API Resources for shaped API output
- notifications for user-facing delivery flows
- events when they reduce tight coupling
- custom exceptions in `app/Exceptions` for meaningful domain failures
- project-specific configuration in existing files such as `config/custom.php` and `config/settings.php`

Avoid these patterns unless there is a strong project-specific reason:

- queries inside Blade templates
- raw SQL inside controllers
- synchronous bulk work in request cycles
- `Model::all()` for large datasets
- loading unnecessary model columns when `select(...)` would do
- routine logging in normal success paths

For new Laravel features, verify:

- validation exists
- authorization exists
- tenant scope is preserved where applicable
- queues are used where appropriate
- relationships are eager loaded
- only the required data is selected from the database where practical
- exception handling is explicit where failures matter
- logging is limited to exception paths or explicitly required audited events
- configurable values are placed in existing config files instead of hardcoded in application logic
