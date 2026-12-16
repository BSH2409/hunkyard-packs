---
surface: communication
tier: edit
languages: all
---

- [record-hidden-decisions] Use implementation comments only for decisions the code cannot show.
  prefer: # Leave pending orders untouched so merchants can retry a payment.
  avoid: # Iterate through paid orders.
- [remove-narration] Remove comments that only narrate edited code whose intent the code already conveys.
- [place-decision-comments] Put an implementation comment directly above the statement or block whose decision it explains.
- [state-workaround-exit] Name the condition for removing that code in a comment or TODO about temporary code.
  prefer: # Remove the fallback when the oldest supported client sends a revision.
  avoid: # TODO: Remove fallback later.
- [remove-commented-implementations] Delete superseded code instead of leaving it commented out when replacing an implementation in a versioned file.
- [explain-local-suppressions] State the local exception that justifies an inline suppression, without exposing sensitive input.
  prefer: # Suppress complexity check for the protocol's fixed dispatch table.
  avoid: # Suppress complexity check.
