---
surface: naming
tier: edit
languages: all
---

- [label-index-key] Name a lookup map for its values and the key that finds them.
  prefer: invoicesByAccountId
  avoid: invoiceMap
- [name-by-role] Name a new value for the role it plays instead of using its type or a catchall noun.
  prefer: pendingInvoices
  avoid: invoiceData
- [spell-out-private-abbreviations] Spell out abbreviated words in identifiers unless the abbreviations are established in the domain or project.
  prefer: billingAddress
  avoid: billAddr
- [name-long-lived-identifiers] Give an identifier visible outside its block a name longer than one character, unless the project gives the letter an established meaning.
  prefer: sessionExpiration
  avoid: s
- [qualify-values-by-role] Name each of several coexisting values of the same kind for its distinct role in the operation.
  prefer: previousBalance, nextBalance
  avoid: balance1, balance2
- [name-policy-literals] Give a number that sets a threshold, delay or limit a named constant, unless the surrounding code states its meaning.
  prefer: sleep(RETRY_DELAY_SECONDS)
  avoid: sleep(37)
- [name-scalar-units] Include the unit in the name of a numeric field or parameter whose unit is ambiguous.
  prefer: timeoutMs
  avoid: timeout
- [pluralize-collections] Use plural nouns for collections of domain objects unless the domain already has a collective noun for the collection.
  prefer: invoices
  avoid: invoice
- [name-positive-booleans] Name a boolean for the positive state instead of its negation.
  prefer: isOpen
  avoid: isNotClosed
- [name-constant-purpose] Name a constant for the policy or quantity it represents instead of the literal it holds.
  prefer: maxRetryAttempts
  avoid: three
- [name-range-endpoints] Say in a range endpoint's name whether it is inclusive or exclusive when the code does not show it.
  prefer: endExclusive
  avoid: end
