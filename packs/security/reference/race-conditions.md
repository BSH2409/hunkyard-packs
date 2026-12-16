---
surface: security
tier: prompt
languages: all
---

- [keep-request-state-local] Keep the current user, tenant and other per-request values in locals, parameters or the framework's request context instead of module globals, class-level fields or singleton fields.
  prefer: def handle(request): user = authenticate(request); return render(user)
  avoid: current_user = authenticate(request)  # module-level, read by helpers
- [branch-on-claim-result] Grant a single-use or limited benefit only after the atomic operation that claims it reports success, when redeeming coupons, spending balances or consuming quota.
  prefer: if update("SET used = 1 WHERE id = ? AND used = 0", id).rowcount == 1: apply_discount()
  avoid: if not coupon.used: apply_discount(); coupon.used = True; coupon.save()
- [increment-before-limit-check] Increment a rate-limit or quota counter atomically and compare the returned count with the limit instead of reading the counter, checking it and incrementing afterwards.
  prefer: if redis.incr(key) > limit: reject()
  avoid: if int(redis.get(key) or 0) < limit: redis.incr(key)
- [scope-idempotency-lookup] Look up idempotency records by authenticated caller, operation and client-supplied key together, so one caller's key cannot return another caller's result.
- [atomic-shared-updates] Use an atomic type or a lock for a read-modify-write on a variable that several threads update, such as `count += 1` or `totals[key] += n`.
  prefer: counter.incrementAndGet()
  avoid: volatile int counter; counter++
- [atomic-collection-operations] Use a concurrent collection's single atomic method such as `computeIfAbsent`, `setdefault` or `LoadOrStore` instead of a contains or get check followed by a put.
  prefer: sessions.computeIfAbsent(key, k -> createSession(k))
  avoid: if (!sessions.containsKey(key)) sessions.put(key, createSession(key))
- [check-and-write-without-suspending] Keep a check of shared in-memory state and the write that depends on it free of `await` between them, or hold an async lock across both.
  prefer: if (!inflight.has(id)) { inflight.add(id); await charge(id) }
  avoid: if (!inflight.has(id)) { await charge(id); inflight.add(id) }
- [confine-non-thread-safe-objects] Give each thread, task or request its own instance of a library object whose documentation does not guarantee concurrent use, such as an ORM session or database connection.
  prefer: private static final DateTimeFormatter ISO = DateTimeFormatter.ISO_DATE
  avoid: private static final SimpleDateFormat ISO = new SimpleDateFormat("yyyy-MM-dd")
- [initialize-shared-state-once] Initialize a lazily created shared object with the runtime's once primitive or a lock around the check instead of an unsynchronized null check.
  prefer: var loadKeys = sync.OnceValue(func() *KeySet { return fetchKeys() })
  avoid: if keys == nil { keys = fetchKeys() }
- [copy-request-values-for-background-work] Copy the request values a background task needs into locals before starting it instead of capturing the request, session or a request-scoped service.
- [release-locks-before-blocking] Release an in-process lock before network calls, disk I/O, sleeps or `await`, working on a copy taken while the lock was held.
  prefer: lock; snapshot = copy(state); unlock; send(snapshot)
  avoid: lock; send(state); unlock
- [release-lease-lock-by-token] Store a unique token as the value of a TTL-based lock and release it with an atomic compare-and-delete on that token instead of deleting the lock key unconditionally.
