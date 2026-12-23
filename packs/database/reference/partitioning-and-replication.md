---
surface: database
tier: prompt
languages: all
---

- [choose-partition-key] Choose a partition key that keeps the common queries within one partition and spreads writes across partitions.
  prefer: partition orders by account_id for per-account screens
  avoid: partition orders by created_on for per-account screens
- [declare-failover-loss-window] State in the design how many recent writes a failover to an asynchronous replica may lose, and how the loss is detected.
- [repair-denormalized-copies] Name, for each denormalized copy, its authoritative source and the process that detects and repairs drift.
