---
surface: jobs
tier: prompt
languages: all
---

- [delivery-idempotency] When a job has a nonrepeatable effect, enforce a stable operation key in the system that applies the effect.
- [keep-replay-key] When a failed job is replayed for the same business intent, reuse its original operation key.
- [retain-deduplication-records] Keep a job's deduplication record for at least as long as the oldest delivery the system can retry or replay.
  prefer: dedupeRetention = 8 days for a 7-day replay window
  avoid: dedupeRetention = 1 day for a 7-day replay window
- [guard-stale-deliveries] When delayed jobs apply entity snapshots, skip snapshots whose version is no newer than the version already applied.
  prefer: apply only if snapshot.version > stored.version
  avoid: apply in delivery order
- [enforce-per-key-order] When job effects depend on order for one entity, serialize deliveries for that entity or enforce the sequence at the consumer.
