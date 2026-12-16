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
- [bound-migration-lock-wait] Set a finite lock-acquisition timeout for the migration when live DDL needs a lock that can block traffic.
- [stage-live-constraint-validation] Validate existing rows separately from enabling enforcement on writes covered by the constraint when the engine supports deferred validation of a new live-table constraint.
- [guard-backfill-writes] Condition the update on the row still needing that initialization when a live backfill initializes a field that serving code can also write.
  prefer: UPDATE orders SET total = ? WHERE id = ? AND total IS NULL
  avoid: UPDATE orders SET total = ? WHERE id = ?
- [verify-migration-restore-path] Verify that a tested restore path covers the affected data before applying destructive live DDL or an irreversible bulk change.
- [throttle-backfill-on-lag] Pause a bulk backfill on a replicated store when measured replication lag exceeds its configured ceiling.
