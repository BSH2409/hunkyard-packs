# Jobs

- [jobs-idempotent] Write every background job so that running it twice with the same arguments leaves the same result.
- [small-arguments] Pass identifiers to a job, not serialized objects, and reload current state when the job runs.
- [recheck-state] At the start of a job, check that the work is still needed; the record may have changed or been deleted since enqueueing.
- [enqueue-after-commit] Enqueue a job only after the transaction that created its data has committed.
- [bounded-retries] Give each job a retry limit with backoff and a defined outcome when retries are exhausted.
- [batch-large-work] Split work over many records into bounded batches that can each fail and retry on their own.
- [job-thin] Keep the job class a thin entry point that calls a domain operation testable without the queue.
