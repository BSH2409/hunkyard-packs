---
surface: errors
tier: prompt
languages: all
---

- [cause-at-log-boundary] Include the original error's type or code as a structured field when logging a translated failure at its reporting boundary.
  prefer: report(paymentFailure, causeType: TimeoutError)
  avoid: report(paymentFailure)
- [one-failure-reporting-owner] Assign incident logging for an unrecovered failure to one boundary instead of logging it again as it propagates.
  prefer: handler reports error propagated by repository
  avoid: repository and handler both report the same error
- [correlate-failure-report] Include the failed request's or job's correlation identifier in the structured failure report when it has one.
  prefer: report(error, requestId)
  avoid: report(error)
- [report-fallback-use] Expose fallback use through a metric or structured event when a dependency failure is masked by an operational fallback.
  prefer: increment("catalog_cache_fallback")
  avoid: return cachedCatalog with no fallback signal
