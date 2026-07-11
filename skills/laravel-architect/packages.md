# Preferred Packages

Use installed packages before introducing new dependencies.

Prefer these packages when the feature fits their purpose:

- `spatie/laravel-permission` for roles, permissions, and guard-aware access control
- `spatie/laravel-activitylog` for admin activity or auditable actions
- `caydeesoft/datatable-generator` for server-side listing and table scaffolding
- `caydeesoft/menu-manager` for navigational menus and menu administration
- `caydeesoft/saas-kit` for SaaS or tenant-oriented project features when the project already depends on it
- `laravel/ui` for auth scaffolding or frontend patterns when the project already uses it

Package rules:

- prefer installed packages over custom reinvention
- do not add a new package without explicit approval
- do not replace an existing package pattern with a new one without a clear reason
- match the project's current package usage before proposing alternatives
