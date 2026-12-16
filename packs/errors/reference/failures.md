---
surface: errors
tier: prompt
languages: all
---

- [local-error-ownership] Keep errors raised and handled within one module private to that module.
- [invalid-startup-config] Stop the process at startup with a configuration error when required configuration is missing or invalid.
- [structured-recoverable-error] Expose a stable type or structured code that callers can branch on when they need to distinguish a failure.
  prefer: ConflictError(expectedVersion)
  avoid: Error("version mismatch")
- [useful-error-message] Name the unmet condition in the diagnostic message when raising a precondition failure.
  prefer: Start date is on or after the end date.
  avoid: Invalid input.
