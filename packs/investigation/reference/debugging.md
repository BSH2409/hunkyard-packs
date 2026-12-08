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
