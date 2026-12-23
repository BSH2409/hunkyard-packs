---
surface: performance
tier: prompt
languages: all
---

- [baseline-before-tuning] Record the current value of the target metric under a documented workload before tuning.
- [attribute-latency] Split one slow operation's time across its stages and dependencies, from a trace of that operation, before choosing what to speed up.
- [match-benchmark-conditions] Run the same workload with matched input, concurrency, environment, and warm-up conditions when comparing revisions.
- [report-run-spread] Report the spread alongside the central estimate when benchmark results vary across runs.
