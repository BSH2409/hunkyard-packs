---
surface: naming
tier: edit
languages: all
---

- [distinguish-domain-concepts] Use distinct terms for domain concepts with different lifecycles, even when they share a representation.
  prefer: billingAccount, signInIdentity
  avoid: account, account2
- [use-domain-vocabulary] Reuse the domain's established term for a concept when naming a value or operation.
  prefer: invoice.void(); invoice.isVoided
  avoid: invoice.void(); invoice.isCancelled
- [rename-changed-meaning] Rename an internal identifier in the same change that alters what it denotes.
  prefer: overdueInvoices = invoices.filter(isOverdue)
  avoid: openInvoices = invoices.filter(isOverdue)
