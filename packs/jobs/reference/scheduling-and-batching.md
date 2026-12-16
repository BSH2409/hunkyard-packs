---
surface: jobs
tier: prompt
languages: all
---

- [scheduled-overlap] Set an explicit overlap policy for scheduled jobs that can outlast their interval.
  prefer: overlap = queueNextRun
  avoid: overlap = schedulerDefault
- [batch-checkpoints] Advance a resumable job's checkpoint only after its bounded batch completes durably.
- [coordinate-singleton-schedules] Coordinate starts through a singleton scheduler or shared claim when a scheduled task should run once across replicas.
  prefer: one shared scheduler for all replicas
  avoid: one local timer per replica
- [declare-missed-run-policy] Define whether ticks missed during downtime are skipped or replayed within a bounded catch-up window for a recurring schedule.
- [schedule-in-business-time] Use a schedule's named time zone, not a fixed offset, when it follows a local business clock.
  prefer: 09:00 America/New_York
  avoid: 09:00 UTC−05:00
- [fence-expired-leases] Require the write destination to reject writes from an expired lease holder after a newer holder takes over when a lease protects job writes.
- [alert-on-stale-schedules] Alert when the last successful run of a recurring job that downstream work relies on exceeds the allowed age.
