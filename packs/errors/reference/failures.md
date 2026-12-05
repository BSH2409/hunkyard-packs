---
surface: errors
tier: prompt
languages: all
---

- [local-error-ownership] Keep errors raised and handled within one module private to that module.
- [invalid-startup-config] When required configuration is missing or invalid, stop the process at startup with a configuration error.
- [structured-recoverable-error] When callers need to distinguish a failure, expose a stable type or structured code they can branch on.
  prefer: ConflictError(expectedVersion)
  avoid: Error("version mismatch")
- [useful-error-message] When raising a precondition failure, name the unmet condition in the diagnostic message.
  prefer: Start date is on or after the end date.
  avoid: Invalid input.
