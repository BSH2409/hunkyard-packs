---
surface: devops
tier: prompt
languages: all
---

- [reproduce-ci-environment] Record the failing revision, job, runtime and any seed or shard of a CI-only failure before changing code or tests.
- [preserve-required-ci-checks] Check that the required checks still run on protected merges and releases after changing pipeline triggers.
- [verify-build-from-clean-state] Build a changed release artifact from a clean checkout with the declared inputs, or report that it has not been built that way.
- [promote-verified-artifact] Deploy the artifact that passed the release checks instead of building a new one.
- [stage-pipeline-tests-by-cost] Run fast deterministic checks before slower suites in a pipeline.
- [preserve-first-test-failure] Keep the first failure and its diagnostics visible when rerunning a failed test in CI.
- [keep-quarantined-tests-visible] Keep running a flaky test you remove from a blocking gate, with its result visible and an owner for the repair.
