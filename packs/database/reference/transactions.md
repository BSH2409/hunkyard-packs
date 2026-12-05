---
surface: database
tier: prompt
languages: all
---

- [atomic-dependent-writes] Commit relational writes that maintain one invariant in the same transaction.
- [guarded-update] When a write depends on a previously read value, guard the write with a condition on that value or hold a lock from read through write.
  prefer: UPDATE orders SET state = ?, version = version + 1 WHERE id = ? AND version = ?
  avoid: UPDATE orders SET state = ? WHERE id = ?
- [order-shared-locks] When transactions lock the same set of records, acquire locks in the same order across the competing write paths.
- [protect-set-invariants] When an invariant depends on a query finding no matching rows, use a constraint or a transaction strategy that prevents concurrent inserts from invalidating that result.
- [keep-remote-io-outside-transaction] Keep calls to remote services outside transactions that hold database locks.
- [restart-aborted-transactions] When retrying a transaction aborted for a deadlock or serialization conflict, rerun the entire transaction from fresh reads.
- [read-own-write] Route reads that need to observe a just-committed write to a primary or a replica known to have applied that commit.
