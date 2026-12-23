---
surface: devops
tier: prompt
languages: all
---

- [define-rollout-stop-signal] Name the user behavior at risk, the signal to watch and the threshold that stops promotion before a staged rollout.
- [smoke-test-affected-workflow] Check the affected workflow end to end after a deployment, or name that check for whoever deploys.
- [test-rollback-with-new-state] Verify the previous version against data written by the new version before relying on rollback when a release writes new persistent state.
- [prepare-forward-recovery] Write down the forward recovery steps, and what triggers them, for each release effect that a rollback cannot undo.
- [own-temporary-release-flags] Record who will remove a temporary rollout flag, and under what condition, when adding it.
