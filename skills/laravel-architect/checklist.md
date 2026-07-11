# Laravel Architect Checklist

- Confirm the change follows current Laravel project conventions.
- Keep controllers thin and delegate business logic to services or jobs.
- Use Form Requests or equivalent validation.
- Use Policies or explicit authorization checks for sensitive actions.
- Verify tenant safety where applicable.
- Create custom exceptions for meaningful workflow failures where appropriate.
- Place configurable values in `config/custom.php` or `config/settings.php` where appropriate.
- Prefer relationships and eager loading over manual repeated queries.
- Select only the required model columns where practical.
- Use ULIDs and migrations for new data structures when appropriate.
- Queue long-running work.
- Avoid routine success-path logging; reserve logging for exception scenarios or explicit audit requirements.
- Confirm no new package was introduced without approval.
- Check tests exist or note the testing gap.
