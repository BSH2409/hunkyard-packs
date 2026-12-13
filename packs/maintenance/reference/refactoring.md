---
surface: architecture
tier: prompt
languages: all
---

- [protect-existing-behavior] Before restructuring code with poorly understood behavior, capture a focused characterization test for an affected public workflow.
- [separate-behavior-from-refactor] When restructuring and changing behavior in the same area, isolate the behavior change in a separately reviewable diff or commit.
- [justify-new-abstraction] When proposing an abstraction during refactoring, identify the current callers and the behavior they can share without losing their differences.
- [bound-debt-repayment] When planning debt repayment, name the recurring symptom and the smallest change whose effect on it can be checked.
- [delete-superseded-internal-tests] When tests at a consolidated module's interface cover the behavior that older tests checked on its internal parts, delete the internal tests.
