---
surface: architecture
tier: edit
languages: python
---

- [annotate-public-signatures] Annotate the parameters and return type of each public function and method.
  prefer: def order_total(items: list[LineItem]) -> Decimal:
  avoid: def order_total(items):
- [default-mutable-args-to-none] Default a parameter that takes a list, dict or set to `None`, and create the value inside the function.
  prefer: def tag(post, tags: list[str] | None = None):
  avoid: def tag(post, tags=[]):
- [manage-resources-with-with] Acquire files, locks, connections and sessions with a `with` statement, unless the object that holds them closes them.
  prefer: with open(path) as report_file:
  avoid: report_file = open(path)
- [chain-reraised-exceptions] Chain a new exception raised while handling another with `raise … from error`.
  prefer: except KeyError as error: raise InvoiceImportError(path) from error
  avoid: except KeyError: raise InvoiceImportError(path)
- [freeze-value-objects] Declare new value objects as frozen dataclasses or named tuples.
  prefer: @dataclass(frozen=True)
  avoid: @dataclass
- [type-ports-as-protocols] Type a new dependency that needs only a few methods with a `typing.Protocol` instead of a base class its implementations inherit.
  prefer: class InvoiceStore(Protocol): …
  avoid: class InvoiceStore(ABC): …
- [stream-large-sequences] Iterate a file or query result of unbounded size with a generator instead of building the full list.
  prefer: for row in read_rows(path):
  avoid: rows = list(read_rows(path)); for row in rows:
- [fail-fast-on-missing-env-vars] Read a required environment variable with `os.environ["NAME"]` at startup instead of `os.getenv` with a silent fallback.
  prefer: API_KEY = os.environ["API_KEY"]
  avoid: API_KEY = os.getenv("API_KEY", "")
- [catch-named-exceptions] Catch named exception classes instead of using a bare `except` or catching `BaseException`.
  prefer: except (ValueError, KeyError):
  avoid: except:
