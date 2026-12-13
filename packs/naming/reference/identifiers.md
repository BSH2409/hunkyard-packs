---
surface: naming
tier: edit
languages: all
---

- [name-by-role] Name a value for the role it plays instead of using its type or a catchall noun.
  prefer: pendingInvoices
  avoid: invoiceData
- [name-scalar-units] When a numeric field or parameter has an ambiguous unit, include the unit in its name.
  prefer: timeoutMs
  avoid: timeout
- [pluralize-collections] Use plural nouns for collections of domain objects unless the domain already has a collective noun for the collection.
  prefer: invoices
  avoid: invoice
- [name-positive-booleans] When a boolean represents one of two complementary states, use the affirmative name of the state that makes it true.
  prefer: isClosed
  avoid: isNotOpen
- [name-constant-purpose] Name a constant for the policy or quantity it represents instead of the literal it holds.
  prefer: maxRetryAttempts
  avoid: three
- [spell-out-private-abbreviations] Spell out abbreviated words in identifiers unless the abbreviations are established in the domain or project.
  prefer: billingAddress
  avoid: billAddr
- [name-long-lived-identifiers] When an identifier is visible outside its declaring block, use more than one character unless the project gives the single letter an established meaning.
  prefer: sessionExpiration
  avoid: s
- [label-index-key] When naming a lookup map, identify what its keys represent.
  prefer: invoicesByAccountId
  avoid: invoiceMap
- [qualify-values-by-role] When multiple values of the same kind coexist, name each for its distinct role in the operation.
  prefer: previousBalance, nextBalance
  avoid: balance1, balance2
- [name-range-endpoints] When naming a range endpoint whose inclusion is ambiguous, identify it as inclusive or exclusive.
  prefer: endExclusive
  avoid: end
- [name-policy-literals] When a numeric literal sets a threshold, delay, or limit whose meaning the surrounding code does not state, replace it with a named constant.
  prefer: sleep(RETRY_DELAY_SECONDS)
  avoid: sleep(37)
