---
surface: jobs
tier: prompt
languages: all
---

- [scheduled-overlap] Set an explicit overlap policy for scheduled jobs that can outlast their interval.
  prefer: overlap = queueNextRun
  avoid: overlap = schedulerDefault
- [batch-checkpoints] Advance a resumable job's checkpoint only after its bounded batch completes durably.
- [coordinate-singleton-schedules] When a scheduled task should run once across replicas, coordinate starts through a singleton scheduler or shared claim.
  prefer: one shared scheduler for all replicas
  avoid: one local timer per replica
- [declare-missed-run-policy] For a recurring schedule, define whether ticks missed during downtime are skipped or replayed within a bounded catch-up window.
- [schedule-in-business-time] When a schedule follows a local business clock, use its named time zone instead of a fixed offset.
  prefer: 09:00 America/New_York
  avoid: 09:00 UTC−05:00
- [fence-expired-leases] When a lease protects job writes, require the write destination to reject writes from an expired lease holder after a newer holder takes over.
- [alert-on-stale-schedules] When downstream work relies on a recurring job's output, alert when its last successful run exceeds the allowed age.
