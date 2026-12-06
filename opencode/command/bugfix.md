---
description: Systematic bug investigation and fix.
agent: orchestrator
---
# /bugfix

Investigate and fix:

$ARGUMENTS

## Phases
1. Reproduce - establish exact steps, environment, observed vs expected. If you cannot reproduce, say so before changing code.
2. Isolate - delegate to debugger to narrow the failing layer using evidence, not guesses.
3. Root cause - state the confirmed cause and the evidence. Do not propose a fix until the cause is identified.
4. Fix - delegate to coder. Minimal diff; no bundled refactors.
5. Regression test - delegate to tester to add a test that fails before the fix and passes after.
6. Review - delegate to reviewer for a focused review.

## Output
Reproduction, root cause with evidence, the fix, the regression test, and related areas at risk. Flag if the bug might exist elsewhere.

