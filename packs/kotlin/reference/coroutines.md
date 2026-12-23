---
surface: architecture
tier: edit
languages: kotlin
---

- [rethrow-cancellation] Rethrow `CancellationException` before a broad `catch` around suspending code handles it as a failure.
  prefer: catch (e: CancellationException) { throw e } catch (e: Exception) { report(e) }
  avoid: catch (e: Exception) { report(e) }
- [supervise-independent-children] Use `supervisorScope` when sibling coroutines should fail independently of each other.
- [inject-dispatchers] Inject coroutine dispatchers into new classes instead of referring to `Dispatchers.IO`, so that tests can substitute one.
  prefer: class Repository(private val ioDispatcher: CoroutineDispatcher)
  avoid: class Repository { suspend fun load() = withContext(Dispatchers.IO) { … } }
- [test-coroutines-with-run-test] Test suspending code with `runTest` and a test dispatcher instead of `runBlocking` with real delays.
- [launch-in-owned-scopes] Launch coroutines in a lifecycle-owned or structured scope such as `viewModelScope` or `coroutineScope` instead of `GlobalScope`.
