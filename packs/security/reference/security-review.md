---
surface: reviews
tier: prompt
languages: all
---

- [list-changed-attack-surface] List the entry points, trust boundaries and privileged operations a diff adds or changes before looking for findings, and give each one a result in the review.
- [trace-source-to-sink] Trace each value the diff takes from a request, file, message, stored record or environment through each call to the query, command, path, template or outbound request that uses it.
- [check-authorization-on-new-entry-points] Check that each route, handler, RPC method, job or resolver a diff adds reaches authentication and a permission check on the specific resource, through its registration and middleware.
- [review-removed-controls] Review deleted and rewritten lines for removed validation, authorization, escaping, signature or rate-limit checks, and report each one that has no replacement on the same path.
- [check-fail-open-paths] Check each changed comparison, default, early return and exception handler in authentication, session, cryptography or permission code for a path that grants access on error.
- [read-whole-security-function] Read the complete function and its callers beyond the changed hunk when a diff touches authentication, session, cryptography or permission code.
- [check-prior-session-acceptance] Check which existing sessions and tokens the server still accepts after a diff changes an authentication or session transition.
- [compare-security-settings] Compare the before and after values of CORS, cookie, TLS, CSP, IAM and CI-permission settings a diff changes, and report each change that widens access.
- [review-dependency-hunks] Review manifest and lockfile hunks for added packages, changed registry or resolved URLs and new install scripts.
- [report-secrets-without-echoing] Check added lines in code, tests, fixtures, configuration and CI files for credentials, private keys and tokens, and report the file and line without repeating the value.
- [check-workflow-injection] Check changed CI workflows for untrusted event fields interpolated into `run` scripts and for privileged triggers that check out pull-request code.
  prefer: env: TITLE: ${{ github.event.pull_request.title }} then run: echo "$TITLE"
  avoid: run: echo "${{ github.event.pull_request.title }}"
- [require-denied-case-test] Check that a diff adding or changing an access rule includes a test in which an actor without the permission is denied.
