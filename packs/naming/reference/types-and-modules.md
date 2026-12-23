---
surface: naming
tier: edit
languages: all
---

- [name-module-capability] Name a new module for the one capability it holds instead of a catchall such as `utils` or `common`.
  prefer: currency_conversion
  avoid: common
- [name-commands-as-requests] Name a command for the action it requests of its handler.
  prefer: IssueRefund
  avoid: RefundIssued
- [name-domain-operations] Name a new service or job class for the domain operation it performs.
  prefer: RenewSubscription
  avoid: SubscriptionManager
- [omit-repeated-owner] Omit the owner's name from a member when the owner is visible at the call site, unless the shorter name would be ambiguous.
  prefer: invoice.total()
  avoid: invoice.invoiceTotal()
- [name-events-as-facts] Name an event for the fact that has already occurred.
  prefer: InvoicePaid
  avoid: PayInvoice
