---
surface: devops
tier: prompt
languages: all
---

- [measure-user-visible-health] When defining a service health indicator, measure a user-visible outcome over a named population and time window.
- [route-actionable-alerts] When adding a page, connect it to an impact signal and name the responding owner and immediate action.
- [verify-recovery-path] When relying on backups for recovery, rehearse a restore and verify the recovered data and user workflow.
- [document-first-response] For a production failure mode that needs intervention, document the first diagnostic check and the escalation route in its runbook.
- [compose-dependency-availability] When a request path requires several dependencies in sequence, set its availability target no higher than the product of their availabilities, or make some of those calls optional.
  prefer: three required 99.9% dependencies → path target of at most 99.7%
  avoid: promise 99.9% on a path with three required 99.9% dependencies
- [survive-component-loss] When an availability target requires surviving the loss of an instance or zone, give each required component redundant capacity that takes over without manual steps.
- [scope-health-checks] Limit a load balancer's health check to the instance's own ability to serve, so an outage of a shared dependency does not remove every instance at once.
  prefer: /healthz checks the process and its local resources
  avoid: /healthz fails whenever the shared database is unreachable
