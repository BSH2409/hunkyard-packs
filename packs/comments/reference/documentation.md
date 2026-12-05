---
surface: communication
tier: edit
languages: all
paths: *.md, **/*.md, docs/**
---

- [describe-current-behavior] Write usage and reference docs as descriptions of current behavior, leaving the history of changes to the project's change records.
  prefer: Set invoiceFormat to export a CSV file.
  avoid: We added invoiceFormat while fixing the export.
- [update-affected-instructions] When an edit changes a documented workflow, update its affected commands or examples in the same change.
- [state-call-preconditions] Document public-call preconditions that callers cannot infer from the signature.
  prefer: Call after the client opens a session.
  avoid: Sends the request.
- [document-observable-side-effects] Document public-call side effects that the operation name and signature leave unclear.
  prefer: Rebuild the report and replace the cached copy.
  avoid: Rebuild the report.
- [document-meaningful-returns] When a return type allows multiple outcomes, document when each returned value occurs.
  prefer: Return null when no report exists.
  avoid: Return a nullable report.
- [document-recoverable-failures] Document public-call failures that callers can distinguish and recover from.
  prefer: Raises VersionConflict when the caller's revision is stale.
  avoid: Raises VersionConflict.
- [document-config-defaults] When documenting a configuration option, state its effective default or that the option is required.
  prefer: REPORT_FORMAT defaults to csv.
  avoid: REPORT_FORMAT sets the output format.
- [document-command-location] When a documented command depends on the working directory, name that directory in the instructions.
  prefer: From the repository root, run make preview.
  avoid: Run make preview.
- [document-module-entry-point] When writing a module overview, identify the public entry point callers should use.
  prefer: Submit receipts through Billing.submitReceipt.
  avoid: Billing has receipt functionality.
