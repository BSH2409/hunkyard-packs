---
surface: api
tier: prompt
languages: all
---

- [compatible-input] When adding a field to an existing request contract, preserve the behavior of callers that omit it.
  prefer: Omitted currency keeps the existing account default.
  avoid: Omitted currency is now rejected.
- [preserve-response-field-types] Keep the type of each published response field stable until its contract is retired.
  prefer: total remains numeric while totalFormatted is added
  avoid: total changes from a number to a formatted string
- [consumer-cutover] Keep a deprecated interface available until usage data or verified consumer migrations show it can be removed.
- [idempotency-payload] When a write API accepts an idempotency key, reject reuse of that key with a different request payload.
  prefer: existingKey + different payload → conflict
  avoid: existingKey + different payload → replay prior result
- [preserve-omission-semantics] When an update contract distinguishes an omitted field from an explicit null, apply changes only for fields present in the request.
  prefer: if request contains dueDate, setDueDate(request.dueDate)
  avoid: setDueDate(request.dueDate or null)
- [claim-api-idempotency-key] When a write API accepts an idempotency key, claim the key atomically before performing the effect.
- [define-inflight-duplicate] When a duplicate request arrives for an in-progress idempotency key, apply the API's documented policy for pending requests, such as a conflict response, status reference, or bounded wait.
- [bound-list-contract] When a new list endpoint can return an unbounded collection, give its request contract a finite default and maximum page size.
  prefer: pageSize defaults to 25 and caps at 100
  avoid: Omitting pageSize returns all rows
- [safe-http-reads] Keep GET and HEAD handlers free of state changes.
  prefer: POST /invoices/42/send
  avoid: GET /invoices/42/send
- [idempotent-put-delete] Implement PUT and DELETE so that repeating the same request leaves the resource in the same state.
