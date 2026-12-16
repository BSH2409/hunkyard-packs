---
surface: naming
tier: edit
languages: all
---

- [name-by-role] Name a value for the role it plays instead of using its type or a catchall noun.
  prefer: pendingInvoices
  avoid: invoiceData
- [name-scalar-units] Include the unit in the name of a numeric field or parameter whose unit is ambiguous.
  prefer: timeoutMs
  avoid: timeout
- [pluralize-collections] Use plural nouns for collections of domain objects unless the domain already has a collective noun for the collection.
  prefer: invoices
  avoid: invoice
- [name-positive-booleans] Name a boolean for the affirmative state that makes it true when it represents one of two complementary states.
  prefer: isClosed
  avoid: isNotOpen
- [name-constant-purpose] Name a constant for the policy or quantity it represents instead of the literal it holds.
  prefer: maxRetryAttempts
  avoid: three
- [spell-out-private-abbreviations] Spell out abbreviated words in identifiers unless the abbreviations are established in the domain or project.
  prefer: billingAddress
  avoid: billAddr
- [name-long-lived-identifiers] Use more than one character unless the project gives the single letter an established meaning when an identifier is visible outside its declaring block.
  prefer: sessionExpiration
  avoid: s
- [label-index-key] Name a lookup map for what its keys represent.
  prefer: invoicesByAccountId
  avoid: invoiceMap
- [qualify-values-by-role] Name each of several coexisting values of the same kind for its distinct role in the operation.
  prefer: previousBalance, nextBalance
  avoid: balance1, balance2
- [name-range-endpoints] Name a range endpoint as inclusive or exclusive when its inclusion is ambiguous.
  prefer: endExclusive
  avoid: end
- [name-policy-literals] Replace a numeric literal that sets a threshold, delay, or limit with a named constant when the surrounding code does not state its meaning.
  prefer: sleep(RETRY_DELAY_SECONDS)
  avoid: sleep(37)
