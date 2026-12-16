---
surface: errors
tier: prompt
languages: all
---

- [specific-recovery] Match an expected failure's specific error type or code, not a broad type or message text, when recovering from it.
- [narrow-handler] Limit a recovery handler's scope to the operation whose failure it can recover from.
- [propagate-unrecovered] Propagate the failure instead of returning a value that callers treat as success or absence when a handler cannot recover an operation.
  prefer: rethrow storageFailure
  avoid: return noRecord
- [cleanup-on-failure] Use a scoped resource or cleanup construct for a resource that needs releasing even when its use fails.
  prefer: with openTemporaryFile() as file: writeReport(file)
  avoid: file = openTemporaryFile(); writeReport(file); file.close()
- [preserve-primary-on-cleanup-failure] Keep the main failure inspectable as the primary failure when cleanup also fails after the main operation failed.
- [honor-cancellation] Propagate a cancelled operation's cancellation according to the caller's contract instead of recovering it as an ordinary failure.
