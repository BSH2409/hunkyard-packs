---
surface: reviews
tier: prompt
languages: all
---

- [minimize-failing-case] Reduce a reproduced failure to the smallest case that still shows the reported symptom.
- [inspect-run-evidence] Read the failing run's stack trace, logs and data before proposing a cause.
- [compare-working-case] Compare a failing run with a similar successful one to find where they first differ, when the failure itself does not show the cause.
- [isolate-diagnostic-variable] Change one suspected factor at a time when testing a hypothesis.
- [verify-causal-prediction] Confirm a suspected cause by checking something else it predicts before proposing a fix.
- [raise-intermittent-repro-rate] Repeat or stress the trigger of an intermittent failure until you know its failure rate, so that you can tell whether a fix worked.
- [list-competing-causes] Name the other causes the evidence still allows, and a check that would separate them, unless the failure itself identifies the cause.
- [tag-debug-instrumentation] Mark temporary debug logging with a unique tag and remove every tagged line before finishing.
  prefer: log("[DEBUG-a4f2] cart total", total)
  avoid: log("cart total", total)
- [record-confirmed-cause] State the confirmed cause of a bug in its fix's commit message or pull request description.
- [fix-at-shared-source] Fix a defect in the shared function it originates in instead of adding guards at its callers, unless the function is third-party code.
