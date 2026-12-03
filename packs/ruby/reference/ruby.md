# Ruby

- [predicate-methods] End methods that return a boolean with a question mark and return only true or false from them.
- [bang-pairs] Define a bang method only alongside a non-bang version, where the bang version raises or mutates.
- [specific-rescue] Rescue specific exception classes; never rescue Exception, and avoid a bare rescue that hides StandardError.
- [custom-errors] Define domain errors as subclasses of StandardError named for the failure, and raise them with a message.
- [no-nil-returns] Do not return nil to signal failure from a method whose callers chain on the result; raise, or return an explicit result object.
- [guard-clauses] Use guard clauses to return early instead of wrapping a method body in a conditional.
- [keyword-arguments] Use keyword arguments for methods with more than two parameters or any boolean parameter.
- [frozen-constants] Freeze constant collections and strings, and add the frozen_string_literal magic comment to new files.
- [enumerable-over-loops] Use Enumerable methods such as map, select and each_with_object instead of manual index loops and accumulator variables.
- [no-monkey-patching] Do not reopen core or third-party classes; use a refinement or a wrapper when behaviour must be added.
- [private-by-default] Make methods private unless another object needs to call them.
- [no-metaprogramming-shortcuts] Use define_method, send and method_missing only when plain methods cannot express the code, and define respond_to_missing? with method_missing.
