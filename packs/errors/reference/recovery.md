---
surface: errors
tier: prompt
languages: all
---

- [specific-recovery] Match the specific error type or code when recovering from an expected failure instead of a broad type or message text.
- [narrow-handler] Limit a recovery handler's scope to the operation whose failure it can recover from.
- [propagate-unrecovered] Let a failure you cannot recover from propagate instead of returning a value that callers read as success or absence.
  prefer: rethrow storageFailure
  avoid: return noRecord
- [cleanup-on-failure] Release a resource through a scoped construct such as `with`, `defer` or `finally`, so that a failure during its use does not leak it.
  prefer: with openTemporaryFile() as file: writeReport(file)
  avoid: file = openTemporaryFile(); writeReport(file); file.close()
- [preserve-primary-on-cleanup-failure] Report the main operation's failure, with the cleanup failure attached, when both fail.
- [honor-cancellation] Let a cancellation propagate instead of handling it as a failure to recover from.
