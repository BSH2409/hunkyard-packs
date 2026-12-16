---
surface: conduct
tier: prompt
languages: all
---

- [confirm-external-actions] Get approval before installing global packages, pushing, deploying, or writing outside the workspace, unless the user has authorized the action.
- [pause-for-scope-expansion] Get approval before starting work that expands the scope beyond the requested outcome.
- [resolve-material-ambiguity] Ask the user which outcome they intend when unresolved interpretations would change the deliverable or its side effects.
- [confirm-active-target] Verify that the active account and environment match the authorized target before an authorized remote mutation.
- [keep-git-hooks-active] Run the repository’s commit hooks when creating an authorized commit.
  prefer: git commit
  avoid: git commit --no-verify
