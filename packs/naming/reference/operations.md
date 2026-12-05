---
surface: naming
tier: edit
languages: all
---

- [name-the-mutation] When an operation changes state, put the state change in its name unless a framework or interface fixes the name.
  prefer: renewSubscription()
  avoid: getSubscription()
- [start-predicates-with-verbs] Start predicate method names with a verb that states the condition, such as `has` for possession or `can` for capability, unless the project uses another form.
  prefer: hasBillingAddress()
  avoid: billingAddress()
- [name-absence-contract] When a module offers strict and optional lookups, use distinct project verbs that tell callers which lookup reports absence as a failure.
  prefer: getRequiredInvoice(id), findInvoice(id)
  avoid: getInvoice(id), lookupInvoice(id)
- [name-event-callbacks] When naming a callback for a specific event, include the event it handles.
  prefer: handlePaymentDeclined
  avoid: handleEvent
