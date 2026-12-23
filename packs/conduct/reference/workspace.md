---
surface: conduct
tier: edit
languages: all
---

- [verify-local-assumptions] Check a package API or configuration key against the version the project uses before relying on it.
- [preserve-existing-edits] Preserve pre-existing edits in an in-scope file while applying your change.
- [keep-unrelated-edits-out] Limit your edits to what the request needs, and leave existing code that breaks a style preference as it is.
- [commit-on-request] Create commits only when the user explicitly requests them.
- [inspect-worktree-state] Check the worktree status for existing edits before your first change to a repository's files.
- [stage-task-hunks] Stage only the hunks that belong to the requested change when making an authorized commit.
