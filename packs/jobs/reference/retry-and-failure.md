---
surface: jobs
tier: prompt
languages: all
---

- [transient-retries] List the transient errors a job retries instead of retrying on every error.
- [retry-attempt-limit] Set a maximum attempt count in each job's retry policy.
  prefer: maxAttempts = 4
  avoid: maxAttempts = unlimited
- [retry-backoff] Space job retries with capped exponential backoff and jitter.
- [terminal-failure] Keep the job identifier and failure category in the failed-job store when a job's attempts run out.
- [bound-job-run-time] Set a runner deadline for jobs whose execution could otherwise hold worker capacity indefinitely.
- [bound-nested-retries] Cap the total attempts when a job's own retries multiply those of a client it calls.
  prefer: 3 deliveries × 2 client attempts = at most 6 calls
  avoid: 3 deliveries × unbounded client retries
