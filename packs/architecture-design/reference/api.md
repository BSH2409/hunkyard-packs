# API

- [contract-first] Decide the request, response and error shapes of an endpoint before implementing it.
- [stable-contracts] Change a published API only additively; removing or renaming a field needs a new version or a deprecation period.
- [consistent-errors] Return errors in one structure across the API, with a machine-readable code and a human-readable message.
- [correct-status] Use status codes for their defined meaning; never report a failure with a success status.
- [paginate-lists] Paginate every list endpoint and cap the page size.
- [idempotent-writes] Make write endpoints that clients may retry idempotent, with an idempotency key where the method is not idempotent by definition.
- [validate-at-edge] Validate and normalize input at the API boundary so inner code receives well-formed values.
- [no-internal-leaks] Do not expose database identifiers, internal field names or stack traces that the contract does not define.
