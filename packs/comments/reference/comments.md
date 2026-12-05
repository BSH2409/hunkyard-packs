---
surface: communication
tier: edit
languages: all
---

- [record-hidden-decisions] Use implementation comments only for decisions the code cannot show.
  prefer: # Leave pending orders untouched so merchants can retry a payment.
  avoid: # Iterate through paid orders.
- [remove-narration] When edited code already conveys its intent, remove comments that merely narrate it.
- [place-decision-comments] Put an implementation comment directly above the statement or block whose decision it explains.
- [state-workaround-exit] In a comment or TODO about temporary code, name the condition for removing that code.
  prefer: # Remove the fallback when the oldest supported client sends a revision.
  avoid: # TODO: Remove fallback later.
- [remove-commented-implementations] When replacing an implementation in a versioned file, delete the superseded code instead of leaving it commented out.
- [explain-local-suppressions] When adding an inline suppression, state the local exception that justifies it without exposing sensitive input.
  prefer: # Suppress complexity check for the protocol's fixed dispatch table.
  avoid: # Suppress complexity check.
