# Services

- [one-operation] Give a service object one domain operation and one public entry point.
- [inject-collaborators] Pass collaborators such as clients, clocks and repositories into a service instead of constructing them inside it.
- [typed-failures] Report expected failures as specific error types or result values the caller can branch on, not as generic exceptions or nil.
- [idempotent-operations] Make any operation that can be retried safe to run twice, using an idempotency key or a check of current state.
- [transaction-scope] Keep a database transaction around the writes that must succeed together, and keep network calls out of it.
- [external-calls-guarded] Wrap each call to an external system with a timeout, bounded retries with backoff, and a defined behaviour when it stays down.
- [observable-transitions] Log or emit an event at each lifecycle transition with the identifiers needed to trace one unit of work.
- [cleanup-order] Release resources in the reverse order they were acquired, and make cleanup safe to run after a partial failure.
