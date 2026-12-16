---
surface: reviews
tier: prompt
languages: all
---

- [reproduce-before-fix] Reproduce the failure with the affected entry point or a focused test before proposing a fix for a runtime finding.
- [anchor-findings] Attach each inline finding to the changed line where the author can address it.
- [describe-defect-impact] State the user or caller outcome caused by each reported defect.
  prefer: A retry after a timeout can send the same receipt twice.
  avoid: This retry handler looks wrong.
- [cite-repo-standards] Cite the repository rule the change violates when reporting a standards violation.
- [mark-optional-feedback] Mark optional review suggestions as non-blocking.
- [prefer-local-fix] Identify the smallest change that resolves the demonstrated problem for affected callers when proposing a review fix.
- [group-shared-cause] Report the shared cause once with references to the affected sites when several hunks exhibit one defect.
