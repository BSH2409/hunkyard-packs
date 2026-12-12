---
surface: errors
tier: edit
languages: typescript, javascript
---

- [handle-every-promise] Await, return, or attach a rejection handler to each promise a function creates.
  prefer: await sendReceipt(order)
  avoid: sendReceipt(order)
- [iterate-async-with-for-of] Iterate with `for…of` or `Promise.all` over a mapped array instead of passing an async callback to `forEach`.
  prefer: for (const id of ids) await sync(id)
  avoid: ids.forEach(async (id) => await sync(id))
- [parallelize-independent-awaits] When awaiting operations that do not depend on each other, start them together with `Promise.all` instead of awaiting each in sequence.
  prefer: const [user, orders] = await Promise.all([loadUser(id), loadOrders(id)])
  avoid: const user = await loadUser(id); const orders = await loadOrders(id)
- [throw-error-objects] Throw `Error` instances or subclasses instead of strings or plain objects.
  prefer: throw new ValidationError('email is required')
  avoid: throw 'email is required'
- [logger-over-console] In production code, write diagnostics through the project's logger instead of `console.log`.
