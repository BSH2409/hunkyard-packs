---
surface: reviews
tier: prompt
languages: all
---

- [minimize-failing-case] Minimize the reproduction while preserving the reported symptom when a runtime failure reproduces.
- [inspect-run-evidence] Inspect the available stack trace, logs, and relevant data from the failing run before proposing a cause.
- [compare-working-case] Trace a failing run and a comparable successful run to the first boundary where their inputs or outcomes diverge.
- [isolate-diagnostic-variable] Vary one candidate cause at a time, holding the rest of the failing setup fixed, when testing a hypothesis.
- [verify-causal-prediction] Check whether the suspected cause predicts an independently observable difference between passing and failing cases before proposing a fix.
- [raise-intermittent-repro-rate] Repeat or stress an intermittent failure's trigger until it fails at a measured rate before testing causes.
- [list-competing-causes] List the other causes the evidence still allows, and an observation that would separate them, before testing a suspected cause.
- [tag-debug-instrumentation] Mark temporary debug logging with a unique tag and remove every tagged line before finishing.
  prefer: log("[DEBUG-a4f2] cart total", total)
  avoid: log("cart total", total)
- [record-confirmed-cause] State the confirmed cause in the commit or pull request description when committing a bug fix.
- [fix-at-shared-source] Fix a defect in the shared function it originates in instead of adding guards at the callers that exposed it.
