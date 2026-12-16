---
surface: communication
tier: edit
languages: all
paths: *.md, **/*.md, docs/**
---

- [describe-current-behavior] Write usage and reference docs as descriptions of current behavior, leaving the history of changes to the project's change records.
  prefer: Set invoiceFormat to export a CSV file.
  avoid: We added invoiceFormat while fixing the export.
- [update-affected-instructions] Update the affected commands and examples in the same change that alters a documented workflow.
- [state-call-preconditions] Document public-call preconditions that callers cannot infer from the signature.
  prefer: Call after the client opens a session.
  avoid: Sends the request.
- [document-observable-side-effects] Document public-call side effects that the operation name and signature leave unclear.
  prefer: Rebuild the report and replace the cached copy.
  avoid: Rebuild the report.
- [document-meaningful-returns] Document when each returned value occurs when a return type allows multiple outcomes.
  prefer: Return null when no report exists.
  avoid: Return a nullable report.
- [document-recoverable-failures] Document public-call failures that callers can distinguish and recover from.
  prefer: Raises VersionConflict when the caller's revision is stale.
  avoid: Raises VersionConflict.
- [document-config-defaults] State a documented configuration option's effective default, or that it is required.
  prefer: REPORT_FORMAT defaults to csv.
  avoid: REPORT_FORMAT sets the output format.
- [document-command-location] Name the working directory in the instructions for a command that depends on it.
  prefer: From the repository root, run make preview.
  avoid: Run make preview.
- [document-module-entry-point] Identify the public entry point callers should use when writing a module overview.
  prefer: Submit receipts through Billing.submitReceipt.
  avoid: Billing has receipt functionality.
