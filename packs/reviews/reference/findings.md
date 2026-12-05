---
surface: reviews
tier: prompt
languages: all
---

- [reproduce-before-fix] Before proposing a fix for a runtime finding, reproduce the failure with the affected entry point or a focused test.
- [anchor-findings] Attach each inline finding to the changed line where the author can address it.
- [describe-defect-impact] State the user or caller outcome caused by each reported defect.
  prefer: A retry after a timeout can send the same receipt twice.
  avoid: This retry handler looks wrong.
- [cite-repo-standards] When reporting a standards violation, cite the repository rule the change violates.
- [mark-optional-feedback] Mark optional review suggestions as non-blocking.
- [prefer-local-fix] When proposing a review fix, identify the smallest change that resolves the demonstrated problem for affected callers.
- [group-shared-cause] When several hunks exhibit one defect, report the shared cause once with references to the affected sites.
