---
surface: api
tier: prompt
languages: all
---

- [workflow-transitions] Route lifecycle state changes through one transition operation that checks the current state before accepting the requested transition.
- [durable-progress] Persist a workflow's progress after each independently committed step, so that it can resume after a restart.
- [recover-partial-workflows] Define, for each committed step of a workflow, how it is completed or compensated when a later step fails.
- [represent-unknown-outcomes] Record an external write that timed out as unresolved until reconciliation shows whether it succeeded.
  prefer: payment.status = pendingConfirmation
  avoid: payment.status = failed
- [carry-remaining-deadline] Cap each downstream call's timeout by the time remaining in the caller's deadline.
  prefer: timeout = min(dependencyTimeout, remainingTime)
  avoid: timeout = dependencyTimeout
- [emit-workflow-transitions] Emit an event with the workflow identifier and the resulting state each time a long-running workflow changes state.
  prefer: workflowTransition(workflowId, nextState)
  avoid: log("workflow progressed")
