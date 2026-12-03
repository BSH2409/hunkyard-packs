# Security

- [no-secrets-in-code] Never put credentials, tokens or keys in source, tests, logs or commit messages; read them from the environment or a secret store.
- [validate-untrusted] Treat every value from a user, file, network or another service as untrusted, and validate type, size and range before use.
- [parameterize-queries] Build SQL, shell commands and HTML through parameterized or escaping APIs, never by concatenating untrusted strings.
- [authorize-every-path] Check authorization on the server for every action and object, not only where the user interface exposes it.
- [least-privilege] Give code, tokens and database users only the permissions the task needs.
- [no-sensitive-logs] Keep passwords, tokens, personal data and full request bodies out of logs and error messages.
- [safe-paths] Resolve and confine any user-influenced file path to an allowed directory before opening it.
- [vetted-crypto] Use the platform's maintained cryptography and authentication libraries; do not write your own.
