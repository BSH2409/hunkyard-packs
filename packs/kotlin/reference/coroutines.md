---
surface: architecture
tier: edit
languages: kotlin
---

- [rethrow-cancellation] When catching exceptions around suspending code, rethrow `CancellationException` instead of handling it as a failure.
  prefer: catch (e: CancellationException) { throw e } catch (e: IOException) { … }
  avoid: runCatching { repository.load() } around a suspend call
- [launch-in-owned-scopes] Launch coroutines in a lifecycle-owned or structured scope such as `viewModelScope` or `coroutineScope` instead of `GlobalScope`.
- [supervise-independent-children] Use `supervisorScope` when sibling coroutines should fail independently of each other.
- [inject-dispatchers] Inject coroutine dispatchers instead of referring to `Dispatchers.IO` directly so tests can substitute a test dispatcher.
  prefer: class Repository(private val ioDispatcher: CoroutineDispatcher)
  avoid: withContext(Dispatchers.IO) inside the repository
- [test-coroutines-with-run-test] Test suspending code with `runTest` and a test dispatcher instead of `runBlocking` with real delays.
