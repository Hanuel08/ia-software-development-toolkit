---
description: Add or improve tests for a given area.
agent: tester
---
# /test

Add or improve tests for:

$ARGUMENTS

## Approach
1. Identify the unit under test and its public contract.
2. Enumerate behaviors: happy path, boundaries, invalid input, error paths, concurrency/ordering concerns.
3. Write the smallest meaningful tests - avoid asserting on implementation details.
4. Use deterministic fixtures; no real external services.
5. Run the tests and report results.

## Output
Each test, what behavior it protects, and the result. Flag any behavior you could not test and why.

