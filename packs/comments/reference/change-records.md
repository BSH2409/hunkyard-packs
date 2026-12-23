---
surface: communication
tier: prompt
languages: all
---

- [summarize-change-in-subject] Write a commit or pull request title that identifies the changed behavior or component.
  prefer: Preserve cart contents when checkout expires
  avoid: Fix checkout
- [record-change-motivation] Use the body of a change record to explain the problem or constraint that prompted the change.
  prefer: Expired checkouts discarded carts people still needed.
  avoid: Updated checkout expiration handling.
- [record-consumer-upgrade] Tell consumers in the release note what to do about a change that needs action from them.
  prefer: Replace the page parameter with cursor before upgrading.
  avoid: Pagination has changed.
- [link-superseding-decisions] Link a superseded architecture decision record to the record that replaces it.
