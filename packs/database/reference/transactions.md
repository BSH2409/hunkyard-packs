---
surface: database
tier: prompt
languages: all
---

- [atomic-dependent-writes] Commit relational writes that maintain one invariant in the same transaction.
- [guarded-update] Guard the write with a condition on that value or hold a lock from read through write when a write depends on a previously read value.
  prefer: UPDATE orders SET state = ?, version = version + 1 WHERE id = ? AND version = ?
  avoid: UPDATE orders SET state = ? WHERE id = ?
- [order-shared-locks] Acquire locks in the same order across the competing write paths when transactions lock the same set of records.
- [protect-set-invariants] Use a constraint or a transaction strategy that prevents concurrent inserts from invalidating that result when an invariant depends on a query finding no matching rows.
- [keep-remote-io-outside-transaction] Keep calls to remote services outside transactions that hold database locks.
- [restart-aborted-transactions] Rerun the entire transaction from fresh reads when retrying a transaction aborted for a deadlock or serialization conflict.
- [read-own-write] Route reads that need to observe a just-committed write to a primary or a replica known to have applied that commit.
