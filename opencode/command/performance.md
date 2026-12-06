---
description: Performance analysis and optimization.
agent: orchestrator
---
# /performance

Analyze performance of:

$ARGUMENTS

## Approach
1. Baseline - measure before optimizing. Without measurement, there is no problem to solve.
2. Profile - use the project's existing tooling to identify the dominant cost.
3. Fix the dominant cost - one change at a time.
4. Re-measure - report before/after numbers and the method used.
5. Guard - add a regression test or benchmark when practical.

## Output
Baseline, bottleneck with evidence, change, measured result, regression guard. Do not claim improvements without measurements.

