---
surface: architecture
tier: edit
languages: all
paths: *.fs, **/*.fs, *.fsi, **/*.fsi, *.fsx, **/*.fsx
---

- [wrap-validated-primitives] Wrap validated primitives in single-case unions created through a validating function.
  prefer: type Email = private Email of string; let createEmail (raw: string) : Result<Email, string> = …
  avoid: type Email = string
- [require-qualified-module-access] Mark a new module whose function names would collide with others as `[<RequireQualifiedAccess>]`.
- [use-task-for-dotnet-interop] Use `task { }` in new code that calls .NET async APIs unless the surrounding module uses `async { }`, and pass the `CancellationToken` through.
- [model-domain-with-unions] Model domain alternatives as discriminated unions instead of class hierarchies.
  prefer: type Payment = Card of CardDetails | Transfer of Iban
  avoid: an abstract Payment class with CardPayment and TransferPayment subclasses
- [return-result-for-expected-failures] Return `Result` for expected failures from new domain functions instead of throwing exceptions.
- [update-records-with-with] Update records with copy-and-update `with` expressions instead of mutable fields.
  prefer: { order with Status = Shipped }
  avoid: order.Status <- Shipped
- [match-instead-of-if-chains] Use pattern matching instead of `if`/`elif` chains to branch over a union or tuple.
- [inject-functions-as-parameters] Pass dependencies to new functions as parameters or a record of functions, keeping interfaces for .NET interop boundaries.
- [return-option-for-absence] Represent a missing value with `Option` instead of `null`.
