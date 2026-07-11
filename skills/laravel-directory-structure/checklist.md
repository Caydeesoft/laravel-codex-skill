# Laravel Directory Structure Checklist

- Confirm the feature is being placed in the existing project structure.
- Reuse existing directories before creating new ones.
- Put controllers in `app/Http/Controllers`.
- Put requests in `app/Http/Requests`.
- Put services in `app/Http/Services`.
- Put DataTables in `app/Http/Datatables` where listing behavior exists.
- Reuse `config/custom.php` and `config/settings.php` for project-specific configuration when applicable.
- Put module views under `resources/views/modules/<module>`.
- Use `index`, `add`, `edit`, and `view` Blade files where relevant.
- Keep callback routes in `routes/callbacks.php` when they are provider-facing.
- Keep naming aligned across controller, service, route, and view directory.
