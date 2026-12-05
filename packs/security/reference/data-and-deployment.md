---
surface: security
tier: prompt
languages: all
---

- [workload-permissions] Scope each workload identity's grants to the resources and actions that workload uses.
- [safe-log-fields] When logging request or dependency failures, select safe diagnostic fields instead of dumping raw payloads or headers.
  prefer: log(status, requestId)
  avoid: log(request.headers, request.body)
- [project-readable-fields] When serializing records for a caller, use an explicit projection of fields the caller is authorized to read.
  prefer: respond with account ID and display name
  avoid: respond with the entire account row
- [record-privilege-changes] When an operation grants or revokes access, record the actor, target, and change in the security audit trail.
- [rotate-exposed-credentials] When handling an exposed credential, revoke or rotate it before relying on deletion of the exposed copy.
- [verify-tls-peer] Keep certificate and hostname verification enabled in deployed HTTPS clients.
  prefer: verify hostname and certificate chain
  avoid: accept any certificate
- [restrict-credentialed-cors] When enabling credentialed cross-origin requests, return an allowed origin from explicit configuration instead of reflecting arbitrary origins.
- [freeze-ci-dependencies] In CI, install dependencies from the project's existing lockfile without allowing dependency resolution to rewrite it.
- [gate-dependency-install-scripts] When adding a dependency that runs installation scripts, allow its scripts only after reviewing what they execute.
- [audit-dependencies-before-release] Before releasing a project with a dependency lockfile, audit the locked dependencies for known vulnerabilities.
- [expire-stored-personal-data] When adding storage for personal data, implement deletion according to the applicable retention policy.
