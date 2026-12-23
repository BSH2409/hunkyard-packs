---
surface: communication
tier: edit
languages: all
---

- [clarify-code-first] Make new code clear through its names and structure instead of adding a comment that explains its logic.
  prefer: return if invoice.past_due?
  avoid: return if invoice.due_on < today # invoice is past due
- [state-decision-reason] State the constraint or rejected alternative behind the choice in a decision comment.
  prefer: # Poll because the provider drops webhooks during maintenance.
  avoid: # Poll the provider for the payment status.
- [update-stale-comments] Correct or delete each comment your change makes inaccurate in the same edit.
- [preserve-decision-comments] Keep existing comments that record a decision when editing the code around them, unless the decision no longer applies.
- [limit-docstrings-to-contract] Write docstrings only for what the signature cannot show, such as preconditions, side effects and what each return value means, unless the project requires docstrings.
  prefer: """Return None when the account has no open invoice."""
  avoid: """Get the open invoice for the account."""
- [keep-fix-history-in-change-records] Record issue numbers, fix dates and accounts of past fixes in change records instead of comments, unless a workaround's comment needs the link to say when it can go.
- [place-decision-comments] Put an implementation comment directly above the statement or block whose decision it explains.
- [state-workaround-exit] Name the condition for removing temporary code in its comment or TODO.
  prefer: # Remove the fallback when the oldest supported client sends a revision.
  avoid: # TODO: Remove fallback later.
- [remove-commented-implementations] Delete code you replace instead of leaving it commented out.
- [explain-local-suppressions] Give the reason an inline lint or type suppression is safe at that spot, in the comment that holds it.
  prefer: # Suppress complexity check for the protocol's fixed dispatch table.
  avoid: # Suppress complexity check.
