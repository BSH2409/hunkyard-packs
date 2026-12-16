---
surface: reviews
tier: prompt
languages: all
---

- [review-against-requirements] Check each requested behavior against the diff, including behavior with no corresponding hunk, when reviewing another author's change.
- [trace-reachable-failure] Trace a reachable path through the callers and guards to the failing behavior before reporting a code defect.
- [compare-with-base] Check whether a defect exists at the review base before calling it a regression.
- [review-test-sensitivity] Identify the incorrect result that would make a changed test's assertion fail when the test is offered as regression coverage.
- [review-entry-point-first] Trace a change's main entry point before its supporting changes when it spreads across files.
- [review-generated-input] Inspect the source change that produced regenerated output in a diff before the output itself.
- [check-unchanged-callers] Inspect unchanged callers and supported existing data for affected behavior when a diff changes a shared contract or default.
- [check-verification-evidence] Check that the evidence for claimed verification exercises the changed behavior through an affected entry point.
- [report-unrequested-behavior] Report behavior in the diff that the spec did not request when reviewing a change against its spec.
