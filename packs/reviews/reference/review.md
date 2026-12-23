---
surface: reviews
tier: prompt
languages: all
---

- [review-against-requirements] Check each requested behavior against the diff, and report any that no change implements.
- [trace-reachable-failure] Trace a reachable path through the callers and guards to the failing behavior before reporting a code defect.
- [compare-with-base] Check whether a defect exists at the review base before calling it a regression.
- [review-test-sensitivity] Name the wrong result that would make a new regression test fail, and report a test that no wrong result would fail.
- [review-entry-point-first] Read a large change from its main entry point before its supporting files.
- [review-generated-input] Review the source change behind regenerated output before the output itself.
- [check-unchanged-callers] Inspect unchanged callers and existing data for affected behavior when a diff changes a shared contract or default.
- [check-verification-evidence] Check that the tests or runs a change cites exercise the changed behavior.
- [report-unrequested-behavior] Report behavior in the diff that the spec did not request when reviewing a change against its spec.
