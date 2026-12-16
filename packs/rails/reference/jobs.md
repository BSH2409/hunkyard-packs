---
surface: rails
tier: edit
languages: ruby
paths: app/jobs/*.rb, app/jobs/**/*.rb, app/mailers/*.rb, app/mailers/**/*.rb
---

- [defer-active-job-enqueue] Set `self.enqueue_after_transaction_commit = true` on a Rails 8 or later job class that needs explicit post-commit deferral.
- [retry-active-job-exceptions] Declare the retryable exception classes with `retry_on` when configuring retries in Active Job.
  prefer: retry_on Net::OpenTimeout, attempts: 3
  avoid: retry_on StandardError, attempts: 3
- [serialize-worker-context] Pass the enqueue-time value as a job argument when `perform` needs a value from `CurrentAttributes`.
- [scope-restored-current] Wrap execution in `Current.set` with a block so the prior values are restored when restoring serialized `CurrentAttributes` for a job.
- [delegate-active-job-work] Have `perform` call the owning model or service method when an Active Job runs a domain operation.
- [preview-mailer-variants] Provide a preview action for each new template when adding a mailer with distinct rendered templates.
- [absolute-mailer-links] Use the named route's `_url` helper to include the host when linking back to the app from an email.
  prefer: order_url(order)
  avoid: order_path(order)
