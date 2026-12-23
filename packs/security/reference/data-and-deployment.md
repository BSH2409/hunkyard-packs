---
surface: security
tier: prompt
languages: all
---

- [workload-permissions] Scope each workload identity's grants to the resources and actions that workload uses.
- [safe-log-fields] Log chosen diagnostic fields of a failed request or dependency call instead of its raw payload or headers.
  prefer: log(status, requestId)
  avoid: log(request.headers, request.body)
- [project-readable-fields] Use an explicit projection of fields the caller is authorized to read when serializing records for a caller.
  prefer: return jsonify(id=account.id, display_name=account.display_name)
  avoid: return jsonify(account.__dict__)
- [record-privilege-changes] Record the actor, target, and change in the security audit trail when an operation grants or revokes access.
- [rotate-exposed-credentials] Ask the user to revoke or rotate an exposed credential, because deleting the exposed copy does not make it safe.
- [verify-tls-peer] Keep certificate and hostname verification enabled in deployed HTTPS clients.
- [restrict-credentialed-cors] Allow credentialed cross-origin requests only from origins listed in configuration instead of reflecting the request's origin.
- [freeze-ci-dependencies] Install dependencies in CI from the project's existing lockfile without allowing dependency resolution to rewrite it.
- [gate-dependency-install-scripts] Allow a new dependency's installation scripts only after reviewing what they execute.
- [audit-dependencies-before-release] Audit the locked dependencies for known vulnerabilities before releasing a project with a dependency lockfile.
- [expire-stored-personal-data] Include new personal data in the application's existing deletion and retention process, or report that it has none.
