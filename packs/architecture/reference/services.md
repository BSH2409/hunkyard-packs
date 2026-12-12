---
surface: api
tier: prompt
languages: all
---

- [service-entry-point] For a service object created for one use case, expose that use case as its sole public operation named `execute`.
  prefer: CloseInvoice.execute(invoiceId)
  avoid: CloseInvoice.close(invoiceId)
- [decide-from-values] When a domain decision needs data from an external system, pass the fetched values to the decision code instead of performing I/O there.
- [stable-constructor-inputs] When a service object is reused, supply per-call inputs to its operation instead of storing them on the instance.
  prefer: SendReceipt(mailClient).execute(invoiceId)
  avoid: SendReceipt(mailClient, invoiceId).execute()
- [configure-deployment-choices] When deployments select different implementations of an operation, inject that choice from deployment configuration instead of branching on environment names.
- [inline-pass-throughs] Inline one-line or single-use helpers unless they isolate a distinct responsibility or give an operation a domain name.
- [cohesive-service-input] When a new operation accepts one or many identifiers for the same role, expose one collection-valued input.
  prefer: execute(accountIds: [accountId])
  avoid: execute(accountId: accountId)
- [encapsulate-required-sequence] When every caller has to invoke public steps in the same order, expose the complete operation as one entry point.
  prefer: reservations.reserve(item)
  avoid: reservations.check(item); reservations.hold(item)
- [specialize-new-use-case] When a new use case needs different behavior from a shared production operation, give the new behavior a separate entry point.
  prefer: issueCourtesyRefund(order)
  avoid: refundOrder(order, courtesyOnly: true)
- [operation-specific-client] When wrapping an external API, expose one method per remote operation instead of a generic request method.
  prefer: billing.createInvoice(params)
  avoid: billing.request("POST", "/invoices", params)
