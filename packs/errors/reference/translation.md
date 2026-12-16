---
surface: errors
tier: prompt
languages: all
---

- [preserve-cause] Retain the original failure as the internal cause when replacing it with another error.
  prefer: raise PaymentUnavailable(cause: timeout)
  avoid: raise PaymentUnavailable()
- [public-error-mapping] Map unexpected failures to the API's generic error response at the transport boundary.
- [map-expected-errors-at-boundary] Translate a known domain failure to its public error code or status at the interface boundary.
  prefer: VersionConflict maps to 409 at the HTTP boundary
  avoid: Domain operation raises Http409
- [add-context-on-wrap] State the failed operation that the underlying error leaves unclear when adding an error wrapper.
  prefer: Read invoice: connection closed
  avoid: Request failed: connection closed
