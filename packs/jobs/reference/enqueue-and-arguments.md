---
surface: jobs
tier: prompt
languages: all
---

- [publish-after-commit] Delay a job's visibility to workers until the open transaction holding its data commits.
- [durable-enqueue] Record the enqueue intent in the same transaction as the change when a committed change requires a job to run.
- [job-record-ids] Pass stable IDs for records whose current state the worker needs to read at execution time.
  prefer: enqueue(RefreshInvoice, invoice.id)
  avoid: enqueue(RefreshInvoice, invoiceSnapshot)
- [compatible-job-payload] Keep workers able to read those payloads until the old deliveries can no longer run when old job payloads can remain queued during a deployment.
  prefer: read legacy IDs and new versioned jobs
  avoid: assume every queued job has the new shape
- [persist-publish-ack] Mark a relayed durable enqueue intent dispatched only after the broker acknowledges publication.
- [ack-durable-result] Acknowledge a consumed job only after its required effects or terminal disposition are durable.
