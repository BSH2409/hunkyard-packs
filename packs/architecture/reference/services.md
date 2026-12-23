---
surface: api
tier: prompt
languages: all
---

- [service-entry-point] Give a service object created for one use case a single public operation named `execute`, unless the project's services use another name.
  prefer: CloseInvoice.execute(invoiceId)
  avoid: CloseInvoice.close(invoiceId)
- [decide-from-values] Fetch external data before a domain decision and pass in the values, so that the decision code does no I/O.
- [stable-constructor-inputs] Pass per-call inputs to a reused service object's operation instead of storing them on the instance.
  prefer: SendReceipt(mailClient).execute(invoiceId)
  avoid: SendReceipt(mailClient, invoiceId).execute()
- [configure-deployment-choices] Inject the implementation an operation uses from deployment configuration instead of branching on environment names.
- [inline-pass-throughs] Write one-line or single-use logic inline in new code instead of extracting a helper, unless the helper isolates a distinct responsibility or names a domain operation.
- [cohesive-service-input] Accept one collection parameter, not separate single and plural ones, in an operation that handles one or many of the same identifier.
  prefer: execute(accountIds: [accountId])
  avoid: execute(accountId: accountId, accountIds: [])
- [encapsulate-required-sequence] Expose one operation for public steps that every caller has to run in the same order.
  prefer: reservations.reserve(item)
  avoid: reservations.check(item); reservations.hold(item)
- [specialize-new-use-case] Give a use case that needs different behavior its own entry point instead of a flag parameter on the shared operation.
  prefer: issueCourtesyRefund(order)
  avoid: refundOrder(order, courtesyOnly: true)
- [operation-specific-client] Expose one method per remote operation, not a generic request method, in a wrapper for an external API.
  prefer: billing.createInvoice(params)
  avoid: billing.request("POST", "/invoices", params)
