# Laravel Structure Map

Project root:

`/Users/caydee/Sites/Caydeesoft/PesaView`

## Core Layout

```text
app/
  Broadcasting/
  Casts/
  Console/Commands/
  Enum/
  Events/
  Exceptions/
  Http/
    Controllers/
    Datatables/
    Middleware/
    Requests/
    Resources/
    Services/
  Interfaces/
  Jobs/
    Mpesa/
  Macros/
  Mail/
  Models/
  Notifications/
  Observers/
  Providers/
  Resource/
  Traits/
  Utils/
  View/Components/
bootstrap/
config/
  custom.php
  settings.php
database/
  factories/
  migrations/
  seeders/
public/
resources/
  fonts/
  img/
  js/
    modules/
  scss/
    1-variables/
    2-mixins/
    3-components/
    4-utilities/
    5-vendor/
  views/
    auth/
    components/
    emails/
    errors/
    includes/
    landing/
    mcp/
    modules/
    vendor/
routes/
  ai.php
  api.php
  callbacks.php
  channels.php
  console.php
  web.php
stubs/
tests/
```

## Notable Conventions

- Business services live in `app/Http/Services`.
- Table/list builders live in `app/Http/Datatables`.
- M-Pesa queued logic lives in `app/Jobs/Mpesa`.
- Business module views live in `resources/views/modules/<module>`.
- Provider or webhook endpoints belong in `routes/callbacks.php`.
- The frontend asset pipeline is Mix-based, with SCSS split into numbered layers.
- Module Blade files should normally include `index`, `add`, `edit`, and `view`, with export blades added only when the module needs them.
- Project-specific configuration should reuse files like `config/custom.php` and `config/settings.php` where appropriate.
