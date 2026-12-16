---
surface: api
tier: prompt
languages: all
---

- [service-entry-point] Give a service object created for one use case a single public operation named `execute`.
  prefer: CloseInvoice.execute(invoiceId)
  avoid: CloseInvoice.close(invoiceId)
- [decide-from-values] Pass the fetched values to the decision code instead of performing I/O there when a domain decision needs data from an external system.
- [stable-constructor-inputs] Pass per-call inputs to a reused service object's operation instead of storing them on the instance.
  prefer: SendReceipt(mailClient).execute(invoiceId)
  avoid: SendReceipt(mailClient, invoiceId).execute()
- [configure-deployment-choices] Inject the implementation an operation uses from deployment configuration instead of branching on environment names.
- [inline-pass-throughs] Inline one-line or single-use helpers unless they isolate a distinct responsibility or give an operation a domain name.
- [cohesive-service-input] Accept one collection-valued input for an operation that takes one or many identifiers for the same role.
  prefer: execute(accountIds: [accountId])
  avoid: execute(accountId: accountId)
- [encapsulate-required-sequence] Expose the complete operation as one entry point when every caller has to invoke public steps in the same order.
  prefer: reservations.reserve(item)
  avoid: reservations.check(item); reservations.hold(item)
- [specialize-new-use-case] Give the new behavior a separate entry point when a new use case needs different behavior from a shared production operation.
  prefer: issueCourtesyRefund(order)
  avoid: refundOrder(order, courtesyOnly: true)
- [operation-specific-client] Expose one method per remote operation, not a generic request method, in a wrapper for an external API.
  prefer: billing.createInvoice(params)
  avoid: billing.request("POST", "/invoices", params)
