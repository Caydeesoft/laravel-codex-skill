# Tenant Safety Checklist

- Confirm tenant-owned records carry `tenant_id` where required.
- Scope reads and writes by the active tenant.
- Verify authorization enforces tenant boundaries.
- Check eager loaded relations do not cross tenants.
- Ensure exports and reports are tenant-safe.
- Confirm queued jobs preserve tenant context.
- Check cache keys and signed URLs for tenant awareness.
- Verify admin or impersonation flows do not leak tenant data.
- Note any missing tenant checks in services or policies.
- Confirm callbacks and background flows stay tenant-aware.
