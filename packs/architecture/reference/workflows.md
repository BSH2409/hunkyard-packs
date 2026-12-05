---
surface: api
tier: prompt
languages: all
---

- [workflow-transitions] Route lifecycle state changes through one transition operation that checks the current state before accepting the requested transition.
- [durable-progress] When a workflow spans independently committed steps, persist enough progress to resume after a restart.
- [recover-partial-workflows] When a later workflow step can fail after an earlier step commits, define how to finish or compensate the earlier step.
- [represent-unknown-outcomes] When a timed-out external write may have succeeded, record its outcome as unresolved until reconciliation establishes the result.
  prefer: payment.status = pendingConfirmation
  avoid: payment.status = failed
- [carry-remaining-deadline] When an operation calls another service, cap the downstream call by the time remaining in the caller's deadline.
  prefer: timeout = min(dependencyTimeout, remainingTime)
  avoid: timeout = dependencyTimeout
- [emit-workflow-transitions] When persisting a long-running workflow transition, emit an observable event with the workflow identifier and resulting state.
  prefer: workflowTransition(workflowId, nextState)
  avoid: log("workflow progressed")
