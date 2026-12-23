---
surface: errors
tier: prompt
languages: all
---

- [cause-at-log-boundary] Include the original error's type or code as a structured field when logging a translated failure at its reporting boundary.
  prefer: report(paymentFailure, causeType: TimeoutError)
  avoid: report(paymentFailure)
- [one-failure-reporting-owner] Log an unrecovered failure once, at the boundary that handles it, instead of at each layer it passes through.
  prefer: handler reports error propagated by repository
  avoid: repository and handler both report the same error
- [correlate-failure-report] Include the failed request's or job's correlation identifier in the structured failure report when it has one.
  prefer: report(error, requestId)
  avoid: report(error)
- [report-fallback-use] Count or log each use of a fallback that hides a dependency failure.
  prefer: metrics.increment("catalog_cache_fallback"); return cachedCatalog
  avoid: return cachedCatalog
