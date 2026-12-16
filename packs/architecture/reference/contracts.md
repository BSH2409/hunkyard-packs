---
surface: api
tier: prompt
languages: all
---

- [compatible-input] Preserve the behavior of callers that omit a field newly added to an existing request contract.
  prefer: Omitted currency keeps the existing account default.
  avoid: Omitted currency is now rejected.
- [preserve-response-field-types] Keep the type of each published response field stable until its contract is retired.
  prefer: total remains numeric while totalFormatted is added
  avoid: total changes from a number to a formatted string
- [consumer-cutover] Keep a deprecated interface available until usage data or verified consumer migrations show it can be removed.
- [idempotency-payload] Reject reuse of that key with a different request payload when a write API accepts an idempotency key.
  prefer: existingKey + different payload → conflict
  avoid: existingKey + different payload → replay prior result
- [preserve-omission-semantics] Apply changes only for fields present in the request when an update contract distinguishes an omitted field from an explicit null.
  prefer: if request contains dueDate, setDueDate(request.dueDate)
  avoid: setDueDate(request.dueDate or null)
- [claim-api-idempotency-key] Claim the key atomically before performing the effect when a write API accepts an idempotency key.
- [define-inflight-duplicate] Apply the API's documented policy for pending requests, such as a conflict response, status reference, or bounded wait when a duplicate request arrives for an in-progress idempotency key.
- [bound-list-contract] Give a new list endpoint that can return an unbounded collection a finite default and maximum page size.
  prefer: pageSize defaults to 25 and caps at 100
  avoid: Omitting pageSize returns all rows
- [safe-http-reads] Keep GET and HEAD handlers free of state changes.
  prefer: POST /invoices/42/send
  avoid: GET /invoices/42/send
- [idempotent-put-delete] Implement PUT and DELETE so that repeating the same request leaves the resource in the same state.
