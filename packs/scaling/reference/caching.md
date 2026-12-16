---
surface: performance
tier: prompt
languages: all
---

- [name-cache-staleness-bound] Name a new cache's authoritative store and the maximum staleness its readers accept.
- [key-cache-by-result-inputs] Include every input that changes a cached result in its cache key.
  prefer: report:{accountId}:{locale}:{schemaVersion}
  avoid: report:{reportId} for a report rendered per locale
- [invalidate-after-commit] Invalidate or update the cache entry after the authoritative write commits when a write changes cached data.
  prefer: commit the order update, then delete order:42
  avoid: delete order:42, then commit the order update
- [bound-cache-entry-lifetime] Give each cache entry an expiry no longer than its accepted staleness, even when writes also invalidate it.
- [coalesce-hot-misses] Let one caller recompute an expensive cache entry that many requests miss at once while the others wait or receive the previous value.
- [jitter-bulk-expiry] Add jitter to the expiries of cache entries populated together so they do not expire at the same moment.
  prefer: ttl = 3600 + random(0, 300)
  avoid: ttl = 3600 for every warmed entry
- [survive-cold-cache] Check that the authoritative store can absorb the reads that reach it while the cache is cold or unavailable, or limit the traffic that falls through.
- [persist-before-ack] Persist a write to the durable store before acknowledging it when its data needs to survive a cache node loss.
- [mark-per-user-responses-private] Prevent shared caches from storing responses that contain per-user data.
  prefer: Cache-Control: private, no-store on /account
  avoid: Cache-Control: public, max-age=300 on /account
- [version-long-lived-assets] Put a content hash or version in the URL of a static asset cached for a long period.
  prefer: /assets/app.3f9a1c.js with max-age=31536000
  avoid: /assets/app.js with max-age=31536000
