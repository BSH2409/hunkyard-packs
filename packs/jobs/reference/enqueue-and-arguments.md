---
surface: jobs
tier: prompt
languages: all
---

- [publish-after-commit] When a job depends on data in an open transaction, delay its visibility to workers until that transaction commits.
- [durable-enqueue] When a committed change requires a job to run, record the enqueue intent in the same transaction as the change.
- [job-record-ids] Pass stable IDs for records whose current state the worker needs to read at execution time.
  prefer: enqueue(RefreshInvoice, invoice.id)
  avoid: enqueue(RefreshInvoice, invoiceSnapshot)
- [compatible-job-payload] When old job payloads can remain queued during a deployment, keep workers able to read those payloads until the old deliveries can no longer run.
  prefer: read legacy IDs and new versioned jobs
  avoid: assume every queued job has the new shape
- [persist-publish-ack] When relaying a durable enqueue intent to a broker, mark it dispatched only after the broker acknowledges publication.
- [ack-durable-result] Acknowledge a consumed job only after its required effects or terminal disposition are durable.
