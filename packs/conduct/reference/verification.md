---
surface: conduct
tier: edit
languages: all
---

- [run-affected-checks] Run the automated checks that exercise changed behavior before reporting it as working.
- [keep-verification-enabled] Retain the checks’ scope and assertions while investigating the failure when verification fails.
- [verify-reported-artifacts] Confirm that a cited file path or commit exists in the workspace or version history.
- [state-low-risk-assumptions] State a reversible assumption about an implementation choice in the handoff when proceeding on it.
- [check-final-revision] Rerun a check that a later edit invalidated before citing it as current evidence.
- [distinguish-baseline-failures] Report a failing check that also fails on the untouched baseline as pre-existing, with the baseline result.
- [diagnose-before-retry] Use a failed verification command's output to find a reason for retrying before running it again.
