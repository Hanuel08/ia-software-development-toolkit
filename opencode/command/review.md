---
description: Focused code review of the current change.
agent: reviewer
---
# /review

Review the current diff or:

$ARGUMENTS

## Checklist
- Correctness - does the change do what it claims? Edge cases handled?
- Tests - new behaviors covered? Existing tests still apply? Meaningful, not coverage theater?
- Security - input validation, authorization, secret handling, injection, dependency changes.
- Performance - N+1 queries, unbounded loops, blocking calls, memory pressure.
- Maintainability - naming, duplication, abstraction level, cohesion.
- Compatibility - API/contract changes, migrations, backwards compatibility.
- Conventions - follows docs/standards/*.

## Output
Group findings as Blocking, Should fix, Consider. Cite file:line when possible. If nothing blocking, say so explicitly.

