---
surface: devops
tier: prompt
languages: all
---

- [define-rollout-stop-signal] Name the affected user behavior, the signal to watch, and the threshold that stops promotion before a staged rollout.
- [smoke-test-affected-workflow] Run a smoke check through the affected workflow after deployment and verify its expected result.
- [test-rollback-with-new-state] Verify the previous version against data written by the new version before relying on rollback when a release writes new persistent state.
- [prepare-forward-recovery] Document the forward recovery steps, and the conditions that trigger them, when rollback cannot reverse a release effect.
- [own-temporary-release-flags] Record who will remove a temporary rollout flag, and under what condition, when adding it.
