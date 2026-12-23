---
surface: database
tier: prompt
languages: all
---

- [atomic-dependent-writes] Commit relational writes that maintain one invariant in the same transaction.
- [guarded-update] Guard a write that depends on a value read earlier, by repeating the value in the `WHERE` clause or by holding a lock from the read to the write.
  prefer: UPDATE orders SET state = 'paid' WHERE id = ? AND state = 'pending'
  avoid: UPDATE orders SET state = 'paid' WHERE id = ?
- [order-shared-locks] Lock records in one fixed order, such as by ID, in every transaction that locks several of them.
- [protect-set-invariants] Enforce that no conflicting row exists, such as an overlapping booking, with a constraint or a serializable transaction instead of a query before the insert.
- [keep-remote-io-outside-transaction] Keep calls to remote services outside transactions that hold database locks.
- [restart-aborted-transactions] Rerun the whole transaction from its first read when retrying after a deadlock or serialization failure.
- [read-own-write] Read data you have just committed from the primary, or from a replica known to have applied that commit.
