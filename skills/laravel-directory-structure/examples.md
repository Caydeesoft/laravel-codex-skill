# Laravel Directory Structure Examples

## Example Prompts

- `Where should this new export view live in PesaView?`
- `Create this CRUD module using the existing project structure.`
- `Add an M-Pesa callback flow in the correct folders.`
- `Map this dashboard feature into the current Laravel layout.`

## Example Placement Decisions

- `RefundController` -> `app/Http/Controllers/RefundController.php`
- `RefundRequest` -> `app/Http/Requests/RefundRequest.php`
- `RefundService` -> `app/Http/Services/RefundService.php`
- Refund listing table -> `app/Http/Datatables/RefundDatatable.php`
- Refund views -> `resources/views/modules/refunds/`
- Provider callback endpoint -> `routes/callbacks.php`
- Project-specific configurable refund thresholds -> `config/custom.php` or `config/settings.php` depending on existing usage
