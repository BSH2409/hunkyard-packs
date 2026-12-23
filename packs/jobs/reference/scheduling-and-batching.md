---
surface: jobs
tier: prompt
languages: all
---

- [scheduled-overlap] Set an explicit overlap policy for scheduled jobs that can outlast their interval.
  prefer: schedule(syncProducts, every: "5m", overlap: "skip")
  avoid: schedule(syncProducts, every: "5m")
- [batch-checkpoints] Advance a resumable job's checkpoint only after its bounded batch completes durably.
- [coordinate-singleton-schedules] Run a scheduled task that has to run once across replicas from one scheduler or behind a shared claim.
- [declare-missed-run-policy] State whether a recurring schedule skips the runs missed during downtime or replays them within a bounded window.
- [schedule-in-business-time] Use a schedule's named time zone, not a fixed offset, when it follows a local business clock.
  prefer: 09:00 America/New_York
  avoid: 09:00 UTC−05:00
- [fence-expired-leases] Protect writes made under a lease with a fencing token, so that the destination rejects a holder whose lease has passed to a newer one.
- [alert-on-stale-schedules] Alert when the last successful run of a recurring job that downstream work relies on exceeds the allowed age.
