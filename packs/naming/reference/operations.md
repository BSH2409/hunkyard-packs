---
surface: naming
tier: edit
languages: all
---

- [name-absence-contract] Name strict and optional lookups differently, so that callers can tell which one fails when nothing is found.
  prefer: getRequiredInvoice(id), findInvoice(id)
  avoid: getInvoice(id), lookupInvoice(id)
- [name-the-mutation] Put the state change in the name of an operation that changes state, unless a framework or interface fixes the name.
  prefer: renewSubscription()
  avoid: processSubscription()
- [start-predicates-with-verbs] Start predicate method names with a verb that states the condition, such as `has` for possession or `can` for capability, unless the project uses another form.
  prefer: hasBillingAddress()
  avoid: billingAddress()
- [name-event-callbacks] Include the handled event in the name of a callback, unless a framework fixes the name.
  prefer: handlePaymentDeclined
  avoid: handleEvent
