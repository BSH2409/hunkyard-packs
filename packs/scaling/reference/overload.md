---
surface: api
tier: prompt
languages: all
---

- [set-remote-call-timeouts] Set an explicit timeout on each remote call instead of relying on the client library's default.
  prefer: http.get(url, timeout: 2s)
  avoid: http.get(url)
- [backoff-client-retries] Space attempts with capped exponential backoff and jitter within a fixed attempt limit when a client retries a remote call.
- [bound-work-queues] Bound the depth of each in-process or broker queue and define what producers receive when it is full.
  prefer: reject with 503 and Retry-After when 10,000 items are queued
  avoid: an unbounded in-memory queue
- [shed-load-before-work] Reject new requests before starting expensive work for them when a service is over its admitted concurrency.
- [signal-retryable-overload] Return a retryable status with a retry delay when rejecting a request for overload.
  prefer: 503 with Retry-After: 30
  avoid: 500 with no retry hint
- [defer-slow-request-work] Accept a request that triggers work beyond the endpoint's latency budget, return a status reference, and finish the work asynchronously.
  prefer: 202 Accepted with Location: /exports/123
  avoid: hold the request open until the export finishes
