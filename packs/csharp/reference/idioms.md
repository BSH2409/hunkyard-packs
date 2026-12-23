---
surface: architecture
tier: edit
languages: csharp
---

- [enable-nullable-references] Enable nullable reference types in new projects, and handle the null case instead of silencing a nullable warning with `!`.
  prefer: var user = await users.FindAsync(id) ?? throw new UserNotFoundException(id);
  avoid: var user = (await users.FindAsync(id))!;
- [flow-cancellation-tokens] Accept a `CancellationToken` in new public async methods and pass it to each async call that takes one.
- [keep-scoped-out-of-singletons] Inject scoped services only into scoped or transient services instead of capturing them in a singleton.
- [match-service-lifetimes] Register a service as scoped when it holds per-request state or depends on a scoped service, and as a singleton only when it is thread-safe.
- [record-value-models] Declare immutable value-like models as `record` or `record struct`, and use `class` for entities with identity.
- [bind-typed-options] Bind configuration sections to typed options classes instead of reading configuration keys inside services.
  prefer: public SmtpSender(IOptions<SmtpOptions> options)
  avoid: var host = configuration["Smtp:Host"];
- [replace-dynamic-with-types] Use generics or explicit models instead of `dynamic` in application code.
- [await-instead-of-blocking] Await asynchronous calls instead of blocking on `.Result` or `.Wait()`.
  prefer: var order = await orders.FindAsync(id);
  avoid: var order = orders.FindAsync(id).Result;
