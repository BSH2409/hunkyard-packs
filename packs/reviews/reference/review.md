---
surface: reviews
tier: prompt
languages: all
---

- [review-against-requirements] When reviewing another author’s change, check each requested behavior against the diff, including behavior with no corresponding hunk.
- [trace-reachable-failure] Before reporting a code defect, trace a reachable path through the callers and guards to the failing behavior.
- [compare-with-base] Before calling a defect a regression, check whether it exists at the review base.
- [review-test-sensitivity] When a changed test is offered as regression coverage, identify the incorrect result that would make its assertion fail.
- [review-entry-point-first] When reviewing a change spread across files, trace its main entry point before inspecting supporting changes.
- [review-generated-input] When a diff includes regenerated output, inspect the source change that produced it first.
- [check-unchanged-callers] When a diff changes a shared contract or default, inspect unchanged callers and supported existing data for affected behavior.
- [check-verification-evidence] When a review description claims verification, check that the evidence exercises the changed behavior through an affected entry point.
- [report-unrequested-behavior] When reviewing a change against its spec, report behavior in the diff that the spec did not request.
