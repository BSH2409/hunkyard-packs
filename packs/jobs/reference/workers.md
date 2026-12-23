---
surface: jobs
tier: prompt
languages: all
---

- [delivery-idempotency] Give a job whose effect cannot be repeated an idempotency key, enforced by the system that applies the effect.
- [keep-replay-key] Reuse a failed job's original idempotency key when replaying it.
- [retain-deduplication-records] Keep a job's deduplication record for at least as long as the oldest delivery the system can retry or replay.
  prefer: dedupeRetention = 8 days for a 7-day replay window
  avoid: dedupeRetention = 1 day for a 7-day replay window
- [guard-stale-deliveries] Skip a delivered snapshot whose version is not newer than the one already applied.
  prefer: apply only if snapshot.version > stored.version
  avoid: apply in delivery order
- [enforce-per-key-order] Process one entity's jobs one at a time, or check their sequence at the consumer, when their order affects the result.
