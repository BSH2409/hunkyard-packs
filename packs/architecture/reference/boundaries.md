---
surface: architecture
tier: prompt
languages: all
---

- [invariant-owner] Put each business invariant in the domain module that owns the affected state.
- [authoritative-writer] Route changes to a mutable business fact that several modules use through the one module that owns its authoritative copy.
- [context-interface] Access another bounded context's data through its published interface instead of querying its private tables.
- [dependency-direction] Have an adapter import the domain's port, and keep the domain module free of imports from the adapter.
- [break-module-cycles] Move a contract that two modules need from each other into a third module that both import.
- [translate-adapter-types] Translate framework or vendor objects a dependency returns into domain values at the adapter boundary.
  prefer: invoice.applyPaymentStatus(gateway.paymentStatus(paymentId))
  avoid: invoice.applyPaymentStatus(gateway.fetchPayment(paymentId).raw.status)
- [group-by-bounded-context] Place code that expresses one bounded context's business concepts under that context's namespace.
  prefer: Billing.Invoice
  avoid: Utils.Invoice
- [justify-port-with-two-implementations] Introduce an interface or port only where at least two implementations will use it, counting a production adapter and a test adapter as two.
