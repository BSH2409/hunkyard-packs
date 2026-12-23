---
surface: rails
tier: edit
languages: ruby
paths: app/jobs/*.rb, app/jobs/**/*.rb, app/mailers/*.rb, app/mailers/**/*.rb
---

- [delegate-active-job-work] Have `perform` call the model or service method that owns the domain operation.
- [defer-active-job-enqueue] Set `self.enqueue_after_transaction_commit = true` on a Rails 8 or later job that is enqueued inside the transaction that writes its data.
- [retry-active-job-exceptions] Declare the retryable exception classes with `retry_on` when configuring retries in Active Job.
  prefer: retry_on Net::OpenTimeout, attempts: 3
  avoid: retry_on StandardError, attempts: 3
- [serialize-worker-context] Pass a `Current` value that `perform` needs as a job argument, because `CurrentAttributes` are empty in the worker.
- [scope-restored-current] Set `CurrentAttributes` inside a job with the block form of `Current.set`, so that they reset afterwards.
- [preview-mailer-variants] Provide a preview action for each new template when adding a mailer with distinct rendered templates.
- [absolute-mailer-links] Use the named route's `_url` helper to include the host when linking back to the app from an email.
  prefer: order_url(order)
  avoid: order_path(order)
