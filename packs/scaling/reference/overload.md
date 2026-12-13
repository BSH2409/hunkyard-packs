---
surface: api
tier: prompt
languages: all
---

- [set-remote-call-timeouts] Set an explicit timeout on each remote call instead of relying on the client library's default.
  prefer: http.get(url, timeout: 2s)
  avoid: http.get(url)
- [backoff-client-retries] When a client retries a remote call, space attempts with capped exponential backoff and jitter within a fixed attempt limit.
- [bound-work-queues] Bound the depth of each in-process or broker queue and define what producers receive when it is full.
  prefer: reject with 503 and Retry-After when 10,000 items are queued
  avoid: an unbounded in-memory queue
- [shed-load-before-work] When a service is over its admitted concurrency, reject new requests before starting expensive work for them.
- [signal-retryable-overload] When rejecting a request for overload, return a retryable status with a retry delay.
  prefer: 503 with Retry-After: 30
  avoid: 500 with no retry hint
- [defer-slow-request-work] When a request triggers work that exceeds the endpoint's latency budget, accept it, return a status reference, and finish it asynchronously.
  prefer: 202 Accepted with Location: /exports/123
  avoid: hold the request open until the export finishes
