---
surface: api
tier: prompt
languages: all
---

- [compatible-input] Keep existing callers working when you add a request field, by making it optional with the old behavior as its default.
  prefer: Omitted currency keeps the existing account default.
  avoid: Omitted currency is now rejected.
- [preserve-response-field-types] Keep the type of each published response field stable until its contract is retired.
  prefer: total remains numeric while totalFormatted is added
  avoid: total changes from a number to a formatted string
- [consumer-cutover] Keep a deprecated interface available until usage data or verified consumer migrations show it can be removed.
- [idempotency-payload] Answer a reused idempotency key whose request payload differs from the first one with a conflict error.
  prefer: existingKey + different payload → conflict
  avoid: existingKey + different payload → replay prior result
- [preserve-omission-semantics] Change only the fields present in a partial update such as PATCH, treating an omitted field as unchanged and an explicit null as a request to clear it.
  prefer: if request contains dueDate, setDueDate(request.dueDate)
  avoid: setDueDate(request.dueDate or null)
- [claim-api-idempotency-key] Claim a request's idempotency key atomically before performing the write it protects.
- [define-inflight-duplicate] Answer a duplicate request whose first attempt is still running by one documented policy, such as a conflict response or a status reference.
- [bound-list-contract] Give a new list endpoint that can return an unbounded collection a finite default and maximum page size.
  prefer: pageSize defaults to 25 and caps at 100
  avoid: Omitting pageSize returns all rows
- [safe-http-reads] Keep GET and HEAD handlers free of state changes.
  prefer: POST /invoices/42/send
  avoid: GET /invoices/42/send
- [idempotent-put-delete] Implement PUT and DELETE so that repeating the same request leaves the resource in the same state.
