---
surface: errors
tier: prompt
languages: all
---

- [specific-recovery] When recovering from an expected failure, match its specific error type or code instead of a broad type or message text.
- [narrow-handler] Limit a recovery handler's scope to the operation whose failure it can recover from.
- [propagate-unrecovered] When a handler cannot recover an operation, propagate the failure instead of returning a value that callers treat as success or absence.
  prefer: rethrow storageFailure
  avoid: return noRecord
- [cleanup-on-failure] Use a scoped resource or cleanup construct for a resource that needs releasing even when its use fails.
  prefer: with openTemporaryFile() as file: writeReport(file)
  avoid: file = openTemporaryFile(); writeReport(file); file.close()
- [preserve-primary-on-cleanup-failure] When cleanup also fails after the main operation failed, keep the main failure inspectable as the primary failure.
- [honor-cancellation] When an operation is cancelled, propagate the cancellation according to the caller's contract instead of recovering it as an ordinary failure.
