---
surface: architecture
tier: prompt
languages: all
---

- [protect-existing-behavior] Capture a focused characterization test for an affected public workflow before restructuring code with poorly understood behavior.
- [separate-behavior-from-refactor] Isolate the behavior change in a separately reviewable diff or commit when restructuring and changing behavior in the same area.
- [justify-new-abstraction] Identify the current callers, and the behavior they can share without losing their differences, when proposing an abstraction during refactoring.
- [bound-debt-repayment] Name the recurring symptom, and the smallest change whose effect on it can be checked, when planning debt repayment.
- [delete-superseded-internal-tests] Delete the internal tests when tests at a consolidated module's interface cover the behavior that older tests checked on its internal parts.
