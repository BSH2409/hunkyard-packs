---
surface: architecture
tier: prompt
languages: all
---

- [protect-existing-behavior] Write a characterization test of the affected public behavior before restructuring code whose behavior is poorly understood.
- [separate-behavior-from-refactor] Put a behavior change and a restructuring of the same code in separate commits or diffs.
- [justify-new-abstraction] Name the current callers that would use a proposed abstraction, and the differences between them it has to keep.
- [bound-debt-repayment] Name the recurring problem a cleanup fixes, and the smallest change whose effect on that problem you can check.
- [delete-superseded-internal-tests] Delete a test of a module's internals once your consolidation covers the same case with a test at the module's public interface.
