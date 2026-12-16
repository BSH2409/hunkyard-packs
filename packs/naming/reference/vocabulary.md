---
surface: naming
tier: edit
languages: all
---

- [use-domain-vocabulary] Reuse the domain's established term for a concept when naming a value or operation.
  prefer: invoice.void(); invoice.isVoided
  avoid: invoice.void(); invoice.isCancelled
- [rename-changed-meaning] Rename an internal identifier in the same change that alters what it denotes.
  prefer: overdueInvoices = invoices.filter(isOverdue)
  avoid: openInvoices = invoices.filter(isOverdue)
- [distinguish-domain-concepts] Use distinct terms for domain concepts that have different lifecycle rules even when they share a representation.
  prefer: billingAccount, signInIdentity
  avoid: account, otherAccount
