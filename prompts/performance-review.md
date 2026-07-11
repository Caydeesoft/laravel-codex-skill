# Performance Review Prompt

Review this implementation for performance issues.

Focus on:

- unnecessary queries
- N+1 query risk
- selecting only required model columns
- eager loading only required relations and columns
- pagination strategy
- indexing needs for filtering and sorting
- expensive loops or transformations in PHP
- synchronous long-running work
- repeated external calls
- unnecessary payload size in responses or views

For pagination, prefer checking whether:

- `cursorPaginate()` is better for very large tables
- `simplePaginate()` is enough when total counts are not required
- `paginate()` is justified when totals are needed
- sorting uses deterministic indexed columns

For Laravel projects, flag:

- `Model::all()` on large datasets
- missing `select(...)` where practical
- collection filtering that should happen in SQL
- heavy accessors on paginated lists
- export queries that load too much data at once

Output format:

1. Findings first, ordered by severity.
2. File references where available.
3. Impact explanation for each issue.
4. Practical optimization recommendations.
5. Final verdict: `ready`, `ready with follow-ups`, or `not ready`.
