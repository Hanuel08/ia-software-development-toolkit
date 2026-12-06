---
description: End-to-end workflow to plan, implement, and verify a new feature.
agent: orchestrator
---
# /feature

Workflow for the feature request:

$ARGUMENTS

## Phases
1. Clarify - restate the goal, acceptance criteria, and open questions. Ask only for information the repository cannot answer.
2. Plan - delegate to the planner agent for a short plan (files, approach, risks). Do not implement before approval.
3. Research - delegate to researcher if an external API, library version, or unfamiliar code path is involved.
4. Implement - delegate to coder (and a specialized/* agent when domain-specific). Keep steps small and reviewable.
5. Test - delegate to tester to add unit/integration tests for success, edge cases, and failure paths.
6. Review - delegate to reviewer, and to specialized/web-development/ui-ux or specialized/mobile-development/accessibility when relevant.
7. Verify - run lint, type checks, and tests. Report exactly what was executed and what passed.

## Output
Summary with: what changed, files touched, tests executed, risks, follow-ups. Do not claim verification that did not happen.

