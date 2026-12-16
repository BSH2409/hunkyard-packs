---
surface: api
tier: prompt
languages: all
---

- [workflow-transitions] Route lifecycle state changes through one transition operation that checks the current state before accepting the requested transition.
- [durable-progress] Persist enough progress to resume after a restart when a workflow spans independently committed steps.
- [recover-partial-workflows] Define how to finish or compensate the earlier step when a later workflow step can fail after an earlier step commits.
- [represent-unknown-outcomes] Record a timed-out external write that may have succeeded as unresolved until reconciliation establishes the result.
  prefer: payment.status = pendingConfirmation
  avoid: payment.status = failed
- [carry-remaining-deadline] Cap the downstream call by the time remaining in the caller's deadline when an operation calls another service.
  prefer: timeout = min(dependencyTimeout, remainingTime)
  avoid: timeout = dependencyTimeout
- [emit-workflow-transitions] Emit an observable event with the workflow identifier and resulting state when persisting a long-running workflow transition.
  prefer: workflowTransition(workflowId, nextState)
  avoid: log("workflow progressed")
