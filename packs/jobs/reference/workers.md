---
surface: jobs
tier: prompt
languages: all
---

- [delivery-idempotency] Enforce a stable operation key in the system that applies the effect when a job has a nonrepeatable effect.
- [keep-replay-key] Reuse a failed job's original operation key when replaying it for the same business intent.
- [retain-deduplication-records] Keep a job's deduplication record for at least as long as the oldest delivery the system can retry or replay.
  prefer: dedupeRetention = 8 days for a 7-day replay window
  avoid: dedupeRetention = 1 day for a 7-day replay window
- [guard-stale-deliveries] Skip snapshots whose version is no newer than the version already applied when delayed jobs apply entity snapshots.
  prefer: apply only if snapshot.version > stored.version
  avoid: apply in delivery order
- [enforce-per-key-order] Serialize deliveries for that entity or enforce the sequence at the consumer when job effects depend on order for one entity.
