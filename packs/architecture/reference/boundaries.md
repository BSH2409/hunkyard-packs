---
surface: architecture
tier: prompt
languages: all
---

- [invariant-owner] Put each business invariant in the domain module that owns the affected state.
- [authoritative-writer] When multiple modules use the same mutable business fact, route changes to its authoritative copy through one owning module.
- [context-interface] Access another bounded context's data through its published interface instead of querying its private tables.
- [dependency-direction] When implementing a domain port, make the adapter depend on the domain contract instead of importing the adapter into the domain module.
- [break-module-cycles] When two modules would import each other for a shared contract, extract the contract into a module that both can import without a cycle.
- [translate-adapter-types] When a dependency returns framework or vendor objects, translate them to domain values at the adapter boundary.
  prefer: invoice.applyPaymentStatus(adapter.paymentStatus(response))
  avoid: invoice.applyPaymentResponse(response)
- [group-by-bounded-context] Place code that expresses one bounded context's business concepts under that context's namespace.
  prefer: Billing.Invoice
  avoid: Utils.Invoice
- [justify-port-with-two-implementations] Introduce an interface or port only where at least two implementations, such as a production adapter and a test adapter, vary across it.
