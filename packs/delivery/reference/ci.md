---
surface: devops
tier: prompt
languages: all
---

- [reproduce-ci-environment] Capture the failing revision, job, runtime, and relevant seed or shard before changing the code or test when investigating a CI-only failure.
- [preserve-required-ci-checks] Verify that the required checks still run for the protected merge and release paths when changing pipeline triggers.
- [verify-build-from-clean-state] Verify a changed release-artifact build from a clean checkout or runner with the declared build inputs.
- [promote-verified-artifact] Promote the versioned artifact that passed the release checks when preparing an authorized deployment.
- [stage-pipeline-tests-by-cost] Run fast deterministic checks early and reserve costlier suites for the boundaries they verify when selecting pipeline checks.
- [preserve-first-test-failure] Keep the first failure and its diagnostics visible when rerunning a failed test in CI.
- [keep-quarantined-tests-visible] Keep a confirmed flaky test removed from a blocking gate running visibly, and link its repair to an owner.
