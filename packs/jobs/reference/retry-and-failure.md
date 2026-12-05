---
surface: jobs
tier: prompt
languages: all
---

- [transient-retries] Configure job retries with an explicit allowlist of transient failure categories.
- [retry-attempt-limit] Set a maximum attempt count in each job's retry policy.
  prefer: maxAttempts = 4
  avoid: maxAttempts = unlimited
- [retry-backoff] Space job retries with capped exponential backoff and jitter.
- [terminal-failure] Retain the job identifier and failure category in the queue's failed-job store when attempts are exhausted.
- [bound-job-run-time] Set a runner deadline for jobs whose execution could otherwise hold worker capacity indefinitely.
- [bound-nested-retries] When a worker calls a client with its own retry policy, cap total attempts across the client and queue retry budgets.
  prefer: 3 deliveries × 2 client attempts = at most 6 calls
  avoid: 3 deliveries × unbounded client retries
