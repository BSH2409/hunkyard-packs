---
surface: architecture
tier: edit
languages: csharp
---

- [enable-nullable-references] Enable nullable reference types for new projects and keep new code free of nullable warnings.
  prefer: <Nullable>enable</Nullable>
  avoid: suppressing nullable warnings with the null-forgiving operator
- [await-instead-of-blocking] Await asynchronous calls instead of blocking on `.Result` or `.Wait()`.
  prefer: var order = await orders.FindAsync(id, cancellationToken);
  avoid: var order = orders.FindAsync(id).Result;
- [flow-cancellation-tokens] Accept a `CancellationToken` in public async methods and pass it to each async call they make.
- [keep-scoped-out-of-singletons] Inject scoped services only into scoped or transient services instead of capturing them in a singleton.
- [match-service-lifetimes] Register stateless shared services as singletons, per-request state as scoped, and lightweight stateless workers as transient.
- [record-value-models] Declare immutable value-like models as `record` or `record struct`, and use `class` for entities with identity.
- [bind-typed-options] Bind configuration sections to typed options classes instead of reading configuration keys inside services.
  prefer: public SmtpSender(IOptions<SmtpOptions> options)
  avoid: var host = configuration["Smtp:Host"];
- [replace-dynamic-with-types] Use generics or explicit models instead of `dynamic` in application code.
