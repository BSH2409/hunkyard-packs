---
surface: naming
tier: edit
languages: all
---

- [name-the-mutation] Put the state change in the name of an operation that changes state, unless a framework or interface fixes the name.
  prefer: renewSubscription()
  avoid: getSubscription()
- [start-predicates-with-verbs] Start predicate method names with a verb that states the condition, such as `has` for possession or `can` for capability, unless the project uses another form.
  prefer: hasBillingAddress()
  avoid: billingAddress()
- [name-absence-contract] Use distinct project verbs that tell callers which lookup reports absence as a failure when a module offers strict and optional lookups.
  prefer: getRequiredInvoice(id), findInvoice(id)
  avoid: getInvoice(id), lookupInvoice(id)
- [name-event-callbacks] Include the handled event in the name of a callback for a specific event.
  prefer: handlePaymentDeclined
  avoid: handleEvent
