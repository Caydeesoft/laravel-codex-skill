# Testing Checklist

- Confirm the highest-risk behavior is covered first.
- Cover the happy path.
- Cover invalid input where relevant.
- Cover authorization failure where relevant.
- Cover exception or failure paths where relevant.
- Cover tenant isolation where relevant.
- Assert meaningful outputs or state changes.
- Avoid brittle or overly implementation-specific assertions.
- Verify logging only occurs in exception scenarios.
- Verify custom exceptions exist where domain failures deserve them.
- Note missing regression coverage explicitly.
- State whether tests were run.
