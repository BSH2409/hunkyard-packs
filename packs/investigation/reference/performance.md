---
surface: performance
tier: prompt
languages: all
---

- [baseline-before-tuning] Before tuning, record the current value of the target metric under a documented workload.
- [attribute-latency] When diagnosing high latency, use timings from the same operation to attribute elapsed time across stages and dependencies.
- [match-benchmark-conditions] When comparing revisions, run the same workload with matched input, concurrency, environment, and warm-up conditions.
- [report-run-spread] When benchmark results vary across runs, report the spread alongside the central estimate.
