---
description: Safe refactor with test guardrails.
agent: orchestrator
---
# /refactor

Refactor the following, preserving behavior:

$ARGUMENTS

## Rules
1. Verify baseline - existing tests pass before starting.
2. Small steps - delegate to coder to refactor in incremental, individually verifiable commits.
3. No behavior change - if the refactor reveals a bug, stop and report it; do not silently fix it in the same change.
4. Test coverage - if the area is untested, add characterization tests first (tester).
5. Review - reviewer confirms behavior preservation.

## Output
Scope, public API stability, test evidence, and any deferred issues found.

