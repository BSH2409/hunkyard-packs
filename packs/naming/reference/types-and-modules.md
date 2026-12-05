---
surface: naming
tier: edit
languages: all
---

- [name-domain-operations] Name a service or job class for the domain operation it performs.
  prefer: RenewSubscription
  avoid: SubscriptionManager
- [omit-repeated-owner] When the owner is visible at the call site, omit its name from the member unless the shorter name would be ambiguous.
  prefer: invoice.total()
  avoid: invoice.invoiceTotal()
- [name-module-capability] When adding a module for a single capability, name the module for that capability instead of using a catchall container name.
  prefer: currency_conversion
  avoid: common
- [name-events-as-facts] Name an event for the fact that has already occurred.
  prefer: InvoicePaid
  avoid: PayInvoice
- [name-commands-as-requests] Name a command for the action it requests of its handler.
  prefer: IssueRefund
  avoid: RefundIssued
