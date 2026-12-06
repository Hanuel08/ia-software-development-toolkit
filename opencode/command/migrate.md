---
description: Plan and execute a safe migration.
agent: orchestrator
---
# /migrate

Migrate:

$ARGUMENTS

## Approach
1. Classify - schema, data, dependency, or infrastructure migration.
2. Plan - delegate to planner (and specialized/web-development/database or specialized/infrastructure/database-admin as appropriate).
3. Rollback - define rollback and verify it is actually executable.
4. Dry run - against a safe local/test environment first.
5. Approval - do not apply to production without explicit confirmation.
6. Verify - post-migration health and data integrity checks.

## Output
Migration plan, rollback procedure, dry-run evidence, required approvals. Never execute destructive operations without approval.

