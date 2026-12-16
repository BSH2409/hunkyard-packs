---
surface: database
tier: prompt
languages: all
---

- [choose-partition-key] Choose a key that keeps common queries within one partition and spreads writes across partitions when partitioning data.
  prefer: partition orders by account_id
  avoid: partition orders by created_on date
- [declare-failover-loss-window] State the window of writes that may be lost, and how they are detected after promotion, when failover can promote an asynchronously replicated copy.
- [repair-denormalized-copies] Name the authoritative source of each copy and the process that detects and repairs drift when denormalizing data.
