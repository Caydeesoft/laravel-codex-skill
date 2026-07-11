# Architecture Review Prompt

Review this implementation for architectural quality.

Focus on:

- separation of concerns
- controller thinness
- service placement
- model responsibility
- validation placement
- authorization placement
- tenant safety where applicable
- maintainability
- extensibility without unnecessary abstraction
- consistency with existing project structure

For Laravel projects, check specifically:

- business logic is not buried in controllers or Blade
- Form Requests are used where appropriate
- Policies or Gates protect sensitive actions
- long-running work is moved to jobs
- relationships are used correctly and eager loaded where needed

Output format:

1. Findings first, ordered by severity.
2. File references where available.
3. Open questions or assumptions.
4. Refactoring recommendations only where justified.
5. Final verdict: `ready`, `ready with follow-ups`, or `not ready`.
