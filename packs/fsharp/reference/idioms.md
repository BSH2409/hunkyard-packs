---
surface: architecture
tier: edit
languages: all
paths: *.fs, **/*.fs, *.fsi, **/*.fsi, *.fsx, **/*.fsx
---

- [model-domain-with-unions] Model domain alternatives as discriminated unions instead of class hierarchies.
  prefer: type Payment = Card of CardDetails | Transfer of Iban
  avoid: an abstract Payment class with CardPayment and TransferPayment subclasses
- [wrap-validated-primitives] Wrap validated primitives in single-case unions created through a validating function.
  prefer: type Email = private Email of string with a create function returning Result
  avoid: email: string passed through domain functions
- [return-option-for-absence] Represent a missing value with `Option` instead of `null`.
- [return-result-for-expected-failures] Return `Result` for expected failures instead of throwing exceptions.
- [update-records-with-with] Update records with copy-and-update `with` expressions instead of mutable fields.
  prefer: { order with Status = Shipped }
  avoid: order.Status <- Shipped
- [match-instead-of-if-chains] Use pattern matching instead of `if`/`elif` chains to branch over a union or tuple.
- [require-qualified-module-access] Mark a module whose function names would collide with others as `[<RequireQualifiedAccess>]`.
- [inject-functions-as-parameters] Pass dependencies as function parameters or a record of functions, keeping interfaces for .NET interop boundaries.
- [use-task-for-dotnet-interop] Use `task { }` for code that calls .NET async APIs, and pass the `CancellationToken` through public async functions.
