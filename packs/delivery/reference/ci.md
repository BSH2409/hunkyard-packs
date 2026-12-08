---
surface: devops
tier: prompt
languages: all
---

- [reproduce-ci-environment] When investigating a CI-only failure, capture the failing revision, job, runtime, and relevant seed or shard before changing the code or test.
- [preserve-required-ci-checks] When changing pipeline triggers, verify that the required checks still run for the protected merge and release paths.
- [verify-build-from-clean-state] When changing how a release artifact is built, verify it from a clean checkout or runner with the declared build inputs.
- [promote-verified-artifact] When preparing an authorized deployment, promote the versioned artifact that passed the release checks.
- [stage-pipeline-tests-by-cost] When selecting pipeline checks, run fast deterministic checks early and reserve costlier suites for the boundaries they verify.
- [preserve-first-test-failure] When rerunning a failed test in CI, keep the first failure and its diagnostics visible.
- [keep-quarantined-tests-visible] When removing a confirmed flaky test from a blocking gate, keep it running visibly and link the repair to an owner.
