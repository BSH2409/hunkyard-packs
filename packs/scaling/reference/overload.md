---
surface: api
tier: prompt
languages: all
---

- [set-remote-call-timeouts] Set an explicit timeout on each remote call or its client instead of relying on the library's default.
  prefer: http.get(url, timeout: 2s)
  avoid: http.get(url)
- [backoff-client-retries] Retry a failed remote call only when repeating it is safe, with capped exponential backoff, jitter and an attempt limit.
- [bound-work-queues] Bound the depth of each in-process or broker queue and define what producers receive when it is full.
  prefer: reject with 503 and Retry-After when 10,000 items are queued
  avoid: an unbounded in-memory queue
- [shed-load-before-work] Reject a request before doing expensive work for it when the service is already at its concurrency limit.
- [signal-retryable-overload] Return a retryable status with a retry delay when rejecting a request for overload.
  prefer: 503 with Retry-After: 30
  avoid: 500 with no retry hint
- [defer-slow-request-work] Design a new endpoint whose work exceeds its latency budget to accept the request, return a status reference and finish asynchronously.
  prefer: 202 Accepted with Location: /exports/123
  avoid: hold the request open until the export finishes
