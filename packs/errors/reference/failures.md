---
surface: errors
tier: prompt
languages: all
---

- [local-error-ownership] Define an error that is raised and handled inside one module in that module, without exporting it.
- [invalid-startup-config] Stop the process at startup with a configuration error when required configuration is missing or invalid.
- [structured-recoverable-error] Expose a stable type or structured code that callers can branch on when they need to distinguish a failure.
  prefer: ConflictError(expectedVersion)
  avoid: Error("version mismatch")
- [useful-error-message] Name the unmet condition in the message of a failed precondition.
  prefer: Start date must be before the end date.
  avoid: Invalid input.
