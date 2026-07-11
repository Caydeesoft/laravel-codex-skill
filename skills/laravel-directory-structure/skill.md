---
name: laravel-directory-structure
description: Project-specific directory structure guidance for the PesaView Laravel 13 application, covering where features, views, routes, services, jobs, and module assets belong.
version: 1.0.0
author: Caydeesoft Solutions
---

# PesaView Directory Structure

## Purpose

Use this skill whenever creating, moving, reviewing, or extending files for the
PesaView project at `/Users/caydee/Sites/Caydeesoft/PesaView`.

The objective is to place new code in the existing project structure instead of
inventing a new layout.

---

## Activate When

Automatically activate this skill when the task involves:

- creating a new feature in PesaView
- deciding where a file should live
- reorganizing Laravel files
- building a module
- adding routes
- adding views
- adding payment logic
- adding DataTables
- adding reusable service classes

---

## Prompt Patterns

Typical prompts that should activate this skill:

- `Where should this file live in PesaView?`
- `Create this module using the existing project structure.`
- `Add views, routes, and services for this feature in the correct folders.`
- `Organize this payment callback flow according to the project layout.`
- `Map this CRUD feature into the current directory structure.`

---

## Project Identity

This project is a Laravel 13 application with:

- PHP 8.3 declared in `composer.json`
- Laravel Mix via `webpack.mix.cjs`
- Bootstrap-oriented frontend structure
- custom stubs in `stubs/`
- package-driven features such as permissions, activity logs, WhatsApp, MCP, and M-Pesa

Treat the current structure as canonical unless the user explicitly asks to
reorganize it.

---

## Top-Level Layout

Key top-level directories:

- `app/`
- `bootstrap/`
- `config/`
- `database/`
- `public/`
- `resources/`
- `routes/`
- `stubs/`
- `tests/`

Ignore generated or dependency directories when deciding feature placement:

- `vendor/`
- `node_modules/`
- `.git/`

Within `config/`, treat project-specific configuration files as established
conventions, including:

- `config/custom.php`
- `config/settings.php`

Prefer extending these existing configuration files when the feature belongs to
their purpose instead of introducing ad hoc config patterns.

---

## App Layer Placement

Use these directories consistently:

- `app/Http/Controllers` for controllers
- `app/Http/Requests` for Form Requests
- `app/Http/Resources` for API resources
- `app/Http/Middleware` for HTTP middleware
- `app/Http/Services` for business services used by controllers, jobs, or callbacks
- `app/Http/Datatables` for DataTable classes
- `app/Models` for Eloquent models
- `app/Jobs` for queued work
- `app/Jobs/Mpesa` for M-Pesa-specific queued work
- `app/Events` for domain and broadcast events
- `app/Notifications` for notifications
- `app/Mail` for mailables
- `app/Observers` for model observers
- `app/Providers` for service providers
- `app/View/Components` for Blade components
- `app/Traits` for narrow reusable traits
- `app/Casts` for custom Eloquent casts
- `app/Enum` for enums
- `app/Exceptions` for custom exception classes
- `app/Interfaces` for explicit contracts already used by the project
- `app/Utils` for small utilities only when a service, model, or class-specific home is not a better fit
- `app/Broadcasting` for broadcast channel classes
- `app/Console/Commands` for artisan commands
- `app/Macros` for framework or collection macros

Avoid placing business logic directly in controllers when `app/Http/Services`
is the existing pattern.

When a feature depends on configurable project behavior, check whether it
belongs in:

- `config/custom.php` for project-specific operational or business settings
- `config/settings.php` for application settings already modeled there

---

## Route Placement

Keep routes separated by transport and concern:

- `routes/web.php` for browser routes
- `routes/api.php` for API endpoints
- `routes/callbacks.php` for provider callbacks such as payment or webhook callbacks
- `routes/channels.php` for broadcast channels
- `routes/console.php` for console route definitions
- `routes/ai.php` for AI-related routes already recognized by the project

Do not mix callback endpoints into general web routes when `routes/callbacks.php`
is the existing convention.

---

## Views and Frontend Placement

Use these directories for view files:

- `resources/views/modules/<module>` for application modules
- `resources/views/components` for Blade view components
- `resources/views/includes` for shared partials
- `resources/views/auth` for auth screens
- `resources/views/landing` for marketing or landing pages
- `resources/views/emails` for email templates
- `resources/views/errors` for error pages
- `resources/views/mcp` for MCP-related views
- `resources/views/vendor/*` only when overriding vendor package views

For a new business module, prefer:

- controller in `app/Http/Controllers`
- request in `app/Http/Requests`
- service in `app/Http/Services`
- datatable in `app/Http/Datatables` when listing records
- views in `resources/views/modules/<module>`

Keep module names consistent across controller, service, datatable, route name,
and view directory.

When a module uses a DataTable, expose a dedicated `datatable()` controller
action. Inject the request and the module-specific DataTable, map the incoming
column indexes to database columns, and return the generated data as JSON:

```php
use App\Http\Datatables\ProductDatatable;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

public function datatable(
    Request $request,
    ProductDatatable $datatable,
): JsonResponse {
    $datatable->columns = [
        1 => 'product_name',
        3 => 'prefix',
        4 => 'can_verify',
    ];

    return response()->json($datatable->data($request));
}
```

Adjust the DataTable class and sortable column map for the module. Keep the
column indexes aligned with the table rendered by the listing view, and do not
put the listing query directly in the controller.

For module Blade files, prefer a predictable structure inside
`resources/views/modules/<module>`:

- `index.blade.php` for listing
- `add.blade.php` for create screens
- `edit.blade.php` for update screens
- `view.blade.php` for detail screens
- export blades only when the module supports printable or downloadable output

If exports are needed, keep those Blade files in the same module directory using
clear names such as:

- `export.blade.php`
- `export-pdf.blade.php`
- `report.blade.php`

Do not place module-specific CRUD or export blades in `includes/` or unrelated
view folders.

Keep Blade names aligned with controller methods and route names so navigation
and maintenance stay predictable.

Preferred mapping:

- `index.blade.php` -> `index()` -> `<module>.index`
- `add.blade.php` -> `create()` or `add()` -> `<module>.create` or `<module>.add`
- `edit.blade.php` -> `edit($id)` -> `<module>.edit`
- `view.blade.php` -> `show($id)` or `view($id)` -> `<module>.show` or `<module>.view`
- `export*.blade.php` -> `export()` or format-specific export actions -> `<module>.export`

Prefer standard Laravel resource-style action names where possible:

- `index`
- `create`
- `store`
- `show`
- `edit`
- `update`
- `destroy`

If the existing module already uses `add` or `view` naming, follow the existing
module convention instead of mixing styles within that module.

For routes:

- use GET routes for `index`, `create` or `add`, `edit`, `show` or `view`, and export screens
- use POST routes for `store`
- use PUT or PATCH routes for `update`
- use DELETE routes for `destroy`

For exports:

- keep export route names under the same module namespace, such as `<module>.export`
- use dedicated actions when exporting PDF, print, CSV, or Excel output
- return Blade-based export views only when the export flow genuinely renders HTML before download or print

---

## Resource Asset Placement

Use:

- `resources/js` for project JavaScript
- `resources/js/modules` for scoped JS modules
- `resources/scss` for styles
- `resources/scss/1-variables` for variables
- `resources/scss/2-mixins` for mixins
- `resources/scss/3-components` for component styles
- `resources/scss/4-utilities` for utility styles
- `resources/scss/5-vendor` for vendor style overrides
- `resources/fonts` for fonts
- `resources/img` for images

Follow the existing numbered SCSS organization instead of adding ad hoc style
folders.

---

## Database Placement

Use:

- `database/migrations` for schema changes
- `database/seeders` for seeders
- `database/factories` for factories

Every substantial feature should place schema changes and supporting data setup
here instead of embedding setup logic elsewhere.

---

## Stubs and Code Generation

This project has a populated `stubs/` directory, including custom stubs for:

- controllers
- datatables
- jobs
- requests
- policies
- MCP resources and tools
- migrations
- models
- tests

When generating new classes, prefer matching the structure implied by these
stubs instead of introducing a conflicting pattern.

---

## Feature Mapping

For common feature types, place code as follows:

- CRUD module: controller, request, service, model, datatable, module views, routes, migration
- CRUD module blades: `index`, `add`, `edit`, `view`, plus export blades when the feature requires printable or downloadable output
- M-Pesa flow: service, callback route, `app/Jobs/Mpesa` jobs, notifications or mail if needed, persistence in models and migrations
- Reporting feature: controller, service, datatable, email views under `resources/views/emails/reports` when emailed
- Dashboard feature: controller plus `resources/views/modules/dashboard`
- Permission feature: routes, controller, requests, views under `resources/views/modules/permissions`

---

## Placement Rules

Before creating a new directory:

1. Check whether an equivalent directory already exists.
2. Reuse the existing placement pattern.
3. Keep naming aligned with nearby modules.
4. Only introduce a new directory when no existing home is appropriate.

Prefer consistency over theoretical purity.

---

## Output

When this skill is used, provide a short Structure Review that states:

- which directories were used
- why those locations match PesaView conventions
- whether any new directory was introduced
