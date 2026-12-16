---
surface: security
tier: prompt
languages: all
---

- [workload-permissions] Scope each workload identity's grants to the resources and actions that workload uses.
- [safe-log-fields] Select safe diagnostic fields instead of dumping raw payloads or headers when logging request or dependency failures.
  prefer: log(status, requestId)
  avoid: log(request.headers, request.body)
- [project-readable-fields] Use an explicit projection of fields the caller is authorized to read when serializing records for a caller.
  prefer: respond with account ID and display name
  avoid: respond with the entire account row
- [record-privilege-changes] Record the actor, target, and change in the security audit trail when an operation grants or revokes access.
- [rotate-exposed-credentials] Revoke or rotate an exposed credential before relying on deletion of the exposed copy.
- [verify-tls-peer] Keep certificate and hostname verification enabled in deployed HTTPS clients.
  prefer: verify hostname and certificate chain
  avoid: accept any certificate
- [restrict-credentialed-cors] Return an allowed origin from explicit configuration instead of reflecting arbitrary origins when enabling credentialed cross-origin requests.
- [freeze-ci-dependencies] Install dependencies in CI from the project's existing lockfile without allowing dependency resolution to rewrite it.
- [gate-dependency-install-scripts] Allow a new dependency's installation scripts only after reviewing what they execute.
- [audit-dependencies-before-release] Audit the locked dependencies for known vulnerabilities before releasing a project with a dependency lockfile.
- [expire-stored-personal-data] Implement deletion according to the applicable retention policy when adding storage for personal data.
