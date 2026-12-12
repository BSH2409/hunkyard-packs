---
surface: reviews
tier: prompt
languages: all
---

- [minimize-failing-case] When a runtime failure reproduces, minimize the reproduction while preserving the reported symptom.
- [inspect-run-evidence] Before proposing a cause, inspect the available stack trace, logs, and relevant data from the failing run.
- [compare-working-case] When a comparable run succeeds, trace both runs to the first boundary where the observed inputs or outcomes diverge.
- [isolate-diagnostic-variable] When testing a hypothesis, vary one candidate cause while holding the rest of the failing setup fixed.
- [verify-causal-prediction] Before proposing a fix, check whether the suspected cause predicts an independently observable difference between passing and failing cases.
- [raise-intermittent-repro-rate] When a failure reproduces intermittently, repeat or stress its trigger until it fails at a measured rate before testing causes.
- [list-competing-causes] Before testing a suspected cause, list the other causes the evidence still allows and an observation that would separate them.
- [tag-debug-instrumentation] Mark temporary debug logging with a unique tag and remove every tagged line before finishing.
  prefer: log("[DEBUG-a4f2] cart total", total)
  avoid: log("cart total", total)
- [record-confirmed-cause] When committing a bug fix, state the confirmed cause in the commit or pull request description.
- [fix-at-shared-source] When a defect originates in a shared function, fix it there instead of adding guards at the callers that exposed it.
