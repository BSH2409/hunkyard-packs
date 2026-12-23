---
surface: jobs
tier: prompt
languages: all
---

- [publish-after-commit] Make a job visible to workers only after the transaction holding its data commits.
- [durable-enqueue] Record the enqueue in the same transaction as the change when the job has to run for every committed change.
- [job-record-ids] Pass a record's ID instead of its contents to a job that needs the record's current state.
  prefer: enqueue(RefreshInvoice, invoice.id)
  avoid: enqueue(RefreshInvoice, invoiceSnapshot)
- [compatible-job-payload] Keep workers able to read the job payloads that earlier releases queued until none can still be delivered.
  prefer: invoice_id = args.get("invoice_id") or args["invoice"]["id"]
  avoid: invoice_id = args["invoice_id"]
- [persist-publish-ack] Mark an outbox entry as sent only after the broker acknowledges it.
- [ack-durable-result] Acknowledge a job only after its effects, or its final failure, are stored durably.
