---
surface: communication
tier: prompt
languages: all
---

- [keep-fix-history-in-change-records] Record issue numbers, fix dates, and accounts of past fixes in change records instead of implementation comments.
- [summarize-change-in-subject] Write a commit or pull request title that identifies the changed behavior or component.
  prefer: Preserve cart contents when checkout expires
  avoid: Fix checkout
- [record-change-motivation] Use the body of a change record to explain the problem or constraint that prompted the change.
  prefer: Expired checkouts discarded carts people still needed.
  avoid: Updated checkout expiration handling.
- [record-consumer-upgrade] When release notes announce a change that requires consumer action, include the action consumers need to take.
  prefer: Replace the page parameter with cursor before upgrading.
  avoid: Pagination has changed.
- [link-superseding-decisions] When an architecture decision replaces a recorded decision, link to the replacement from the superseded record.
