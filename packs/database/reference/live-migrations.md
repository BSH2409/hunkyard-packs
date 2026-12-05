---
surface: database
tier: prompt
languages: all
---

- [rolling-schema-compatibility] When application versions overlap during deployment, keep each intermediate schema usable by both versions.
- [live-schema-cutover] When replacing a schema element in use, retire it in a later migration after the old readers and writers are gone and the rollback window has closed.
- [applied-migrations] Correct a deployed migration with a new migration instead of editing the deployed file.
- [backfill-batches] Commit a large backfill in bounded batches independently of the schema migration.
- [online-index-build] When the engine supports online index builds, use that mode to add indexes to live tables with ongoing writes.
- [bound-migration-lock-wait] When live DDL needs a lock that can block traffic, set a finite lock-acquisition timeout for the migration.
- [stage-live-constraint-validation] When the engine supports deferred validation of a new live-table constraint, validate existing rows separately from enabling enforcement on writes covered by the constraint.
- [guard-backfill-writes] When a live backfill initializes a field that serving code can also write, condition the update on the row still needing that initialization.
  prefer: UPDATE orders SET total = ? WHERE id = ? AND total IS NULL
  avoid: UPDATE orders SET total = ? WHERE id = ?
- [verify-migration-restore-path] Before applying destructive live DDL or an irreversible bulk change, verify that a tested restore path covers the affected data.
- [throttle-backfill-on-lag] When a bulk backfill writes to a replicated store, pause it when measured replication lag exceeds its configured ceiling.
