---
surface: database
tier: prompt
languages: all
---

- [choose-partition-key] When partitioning data, choose a key that keeps common queries within one partition and spreads writes across partitions.
  prefer: partition orders by account_id
  avoid: partition orders by created_on date
- [declare-failover-loss-window] When failover can promote an asynchronously replicated copy, state the window of writes that may be lost and how they are detected after promotion.
- [repair-denormalized-copies] When denormalizing data, name the authoritative source of each copy and the process that detects and repairs drift.
