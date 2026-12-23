---
surface: errors
tier: edit
languages: typescript, javascript
---

- [logger-over-console] Write diagnostics through the project's logger, when it has one, instead of `console.log`.
- [handle-every-promise] Await, return, or attach a rejection handler to each promise a function creates.
  prefer: await sendReceipt(order)
  avoid: sendReceipt(order)
- [iterate-async-with-for-of] Iterate with `Promise.all` over a mapped array, or with `for…of` when order matters, instead of passing an async callback to `forEach`.
  prefer: await Promise.all(ids.map((id) => sync(id)))
  avoid: ids.forEach(async (id) => await sync(id))
- [parallelize-independent-awaits] Start independent operations together with `Promise.all` instead of awaiting each in sequence, unless a shared transaction or rate limit needs the sequence.
  prefer: const [user, orders] = await Promise.all([loadUser(id), loadOrders(id)])
  avoid: const user = await loadUser(id); const orders = await loadOrders(id)
- [throw-error-objects] Throw `Error` instances or subclasses instead of strings or plain objects.
  prefer: throw new ValidationError('email is required')
  avoid: throw 'email is required'
