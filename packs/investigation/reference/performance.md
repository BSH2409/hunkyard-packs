---
surface: performance
tier: prompt
languages: all
---

- [baseline-before-tuning] Record the current value of the target metric under a documented workload before tuning.
- [attribute-latency] Use timings from the same operation to attribute elapsed time across stages and dependencies when diagnosing high latency.
- [match-benchmark-conditions] Run the same workload with matched input, concurrency, environment, and warm-up conditions when comparing revisions.
- [report-run-spread] Report the spread alongside the central estimate when benchmark results vary across runs.
