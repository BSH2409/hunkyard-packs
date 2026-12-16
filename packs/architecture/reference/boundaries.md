---
surface: architecture
tier: prompt
languages: all
---

- [invariant-owner] Put each business invariant in the domain module that owns the affected state.
- [authoritative-writer] Route changes to a mutable business fact that several modules use through the one module that owns its authoritative copy.
- [context-interface] Access another bounded context's data through its published interface instead of querying its private tables.
- [dependency-direction] Make the adapter depend on the domain contract instead of importing the adapter into the domain module when implementing a domain port.
- [break-module-cycles] Extract the contract into a module that both can import without a cycle when two modules would import each other for a shared contract.
- [translate-adapter-types] Translate framework or vendor objects a dependency returns into domain values at the adapter boundary.
  prefer: invoice.applyPaymentStatus(adapter.paymentStatus(response))
  avoid: invoice.applyPaymentResponse(response)
- [group-by-bounded-context] Place code that expresses one bounded context's business concepts under that context's namespace.
  prefer: Billing.Invoice
  avoid: Utils.Invoice
- [justify-port-with-two-implementations] Introduce an interface or port only where at least two implementations, such as a production adapter and a test adapter, vary across it.
