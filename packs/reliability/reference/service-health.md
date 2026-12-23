---
surface: devops
tier: prompt
languages: all
---

- [measure-user-visible-health] Measure a user-visible outcome over a named population and time window when defining a service health indicator.
- [route-actionable-alerts] Page someone only for current or imminent user impact, and name the responder and their first action in the alert.
- [verify-recovery-path] Rehearse a restore and check the recovered data and user workflow before relying on backups for recovery.
- [document-first-response] Write the first diagnostic check and the escalation route in the runbook entry of a failure that needs intervention.
- [compose-dependency-availability] Set a request path's availability target no higher than the product of its required dependencies' availabilities, unless retries or fallbacks mask some failures.
  prefer: three required 99.9% dependencies → path target of at most 99.7%
  avoid: promise 99.9% on a path with three required 99.9% dependencies
- [survive-component-loss] Give each required component redundant capacity that takes over without manual steps when an availability target requires surviving the loss of an instance or zone.
- [scope-health-checks] Limit a load balancer's health check to the instance's own ability to serve, so an outage of a shared dependency does not remove every instance at once.
  prefer: /healthz checks the process and its local resources
  avoid: /healthz fails whenever the shared database is unreachable
