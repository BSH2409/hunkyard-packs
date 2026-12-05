---
surface: rails
tier: edit
languages: ruby
paths: app/jobs/*.rb, app/jobs/**/*.rb, app/mailers/*.rb, app/mailers/**/*.rb
---

- [defer-active-job-enqueue] When a Rails 8 or later job needs explicit post-commit deferral, set `self.enqueue_after_transaction_commit = true` on its class.
- [retry-active-job-exceptions] When configuring retries in Active Job, declare the retryable exception classes with `retry_on`.
  prefer: retry_on Net::OpenTimeout, attempts: 3
  avoid: retry_on StandardError, attempts: 3
- [serialize-worker-context] When `perform` needs a value from `CurrentAttributes`, pass the enqueue-time value as a job argument.
- [scope-restored-current] When restoring serialized `CurrentAttributes` for a job, wrap execution in `Current.set` with a block so the prior values are restored.
- [delegate-active-job-work] When an Active Job runs a domain operation, have `perform` call the owning model or service method.
- [preview-mailer-variants] When adding a mailer with distinct rendered templates, provide a preview action for each new template.
- [absolute-mailer-links] When linking back to the app from an email, use the named route's `_url` helper to include the host.
  prefer: order_url(order)
  avoid: order_path(order)
