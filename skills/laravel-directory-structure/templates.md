# Laravel Directory Structure Templates

## Module Mapping Template

```md
Module name:

Controller:

Request:

Service:

Model:

Datatable:

Views:
- index:
- add:
- edit:
- view:
- export:

Routes:

Migration:

Config updates:
- custom.php:
- settings.php:
```

## Placement Review Template

```md
Structure Review

- Directories used:
- Why they match the existing structure:
- New directories introduced:
- Naming consistency checked:
```

## Controller DataTable Method Template

```php
use App\Http\Datatables\<Module>Datatable;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

public function datatable(
    Request $request,
    <Module>Datatable $datatable,
): JsonResponse {
    $datatable->columns = [
        1 => '<sortable_column>',
    ];

    return response()->json($datatable->data($request));
}
```

Replace `<Module>` and `<sortable_column>`, then keep the numeric indexes in
sync with the columns rendered by the module's listing table.
