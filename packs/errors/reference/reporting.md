---
surface: errors
tier: prompt
languages: all
---

- [cause-at-log-boundary] When logging a translated failure at its reporting boundary, include the original error's type or code as a structured field.
  prefer: report(paymentFailure, causeType: TimeoutError)
  avoid: report(paymentFailure)
- [one-failure-reporting-owner] Assign incident logging for an unrecovered failure to one boundary instead of logging it again as it propagates.
  prefer: handler reports error propagated by repository
  avoid: repository and handler both report the same error
- [correlate-failure-report] When the failed request or job has a correlation identifier, include it in the structured failure report.
  prefer: report(error, requestId)
  avoid: report(error)
- [report-fallback-use] When a dependency failure is masked by an operational fallback, expose fallback use through a metric or structured event.
  prefer: increment("catalog_cache_fallback")
  avoid: return cachedCatalog with no fallback signal
