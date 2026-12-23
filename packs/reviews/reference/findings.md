---
surface: reviews
tier: prompt
languages: all
---

- [reproduce-before-fix] Reproduce a runtime failure through its entry point or a focused test before proposing a fix, or label the finding as not reproduced.
- [anchor-findings] Attach each inline finding to the changed line where the author can address it.
- [describe-defect-impact] State the user or caller outcome caused by each reported defect.
  prefer: A retry after a timeout can send the same receipt twice.
  avoid: This retry handler looks wrong.
- [cite-repo-standards] Cite the repository rule the change violates when reporting a standards violation.
- [mark-optional-feedback] Mark optional review suggestions as non-blocking.
- [prefer-local-fix] Propose the smallest change that fixes the demonstrated problem for all affected callers.
- [group-shared-cause] Report a defect that appears in several hunks once, at its cause, with references to the other places.
