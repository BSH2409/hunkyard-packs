---
surface: database
tier: prompt
languages: all
---

- [rolling-schema-compatibility] Keep each intermediate schema usable by both application versions while they overlap during deployment.
- [live-schema-cutover] Retire a replaced schema element in a later migration, after its old readers and writers are gone and the rollback window has closed.
- [applied-migrations] Correct a deployed migration with a new migration instead of editing the deployed file.
- [backfill-batches] Commit a large backfill in bounded batches independently of the schema migration.
- [online-index-build] Add indexes to live tables with ongoing writes through the engine's online index build when it has one.
- [bound-migration-lock-wait] Set a short lock timeout in a migration whose DDL can block traffic on a live table.
- [stage-live-constraint-validation] Add a constraint to a live table in two steps, first enforced for new writes only, then validated against existing rows, when the engine supports it.
- [guard-backfill-writes] Update only rows that still need the value in a live backfill, so that it does not overwrite what serving code has written.
  prefer: UPDATE orders SET total = ? WHERE id = ? AND total IS NULL
  avoid: UPDATE orders SET total = ? WHERE id = ?
- [verify-migration-restore-path] Confirm that a tested restore covers the affected data before running destructive DDL or an irreversible bulk change, or ask the user to confirm it.
- [throttle-backfill-on-lag] Pause a bulk backfill on a replicated store when measured replication lag exceeds its configured ceiling.
