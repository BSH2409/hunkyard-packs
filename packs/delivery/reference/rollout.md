---
surface: devops
tier: prompt
languages: all
---

- [define-rollout-stop-signal] Before a staged rollout, name the affected user behavior, the signal to watch, and the threshold that stops promotion.
- [smoke-test-affected-workflow] After deployment, run a smoke check through the affected workflow and verify its expected result.
- [test-rollback-with-new-state] When a release writes new persistent state, verify the previous version against data written by the new version before relying on rollback.
- [prepare-forward-recovery] When rollback cannot reverse a release effect, document the forward recovery steps and the conditions that trigger them.
- [own-temporary-release-flags] When adding a temporary rollout flag, record who will remove it and under what condition.
