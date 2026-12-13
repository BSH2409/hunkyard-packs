---
surface: architecture
tier: edit
languages: python
---

- [annotate-public-signatures] Annotate the parameters and return type of each public function and method.
  prefer: def order_total(items: list[LineItem]) -> Decimal:
  avoid: def order_total(items):
- [default-mutable-args-to-none] Use `None` as the default for a parameter that takes a mutable value and create the value inside the function.
  prefer: def tag(post, tags: list[str] | None = None):
  avoid: def tag(post, tags=[]):
- [manage-resources-with-with] Acquire files, locks, connections, and sessions with a `with` statement.
  prefer: with open(path) as report_file:
  avoid: report_file = open(path)
- [catch-named-exceptions] Catch named exception classes instead of using a bare `except` or catching `BaseException`.
  prefer: except (ValueError, KeyError):
  avoid: except:
- [chain-reraised-exceptions] When raising a new exception while handling another, chain it with `raise … from error`.
  prefer: raise InvoiceImportError(path) from error
  avoid: raise InvoiceImportError(path)
- [freeze-value-objects] Declare value objects as frozen dataclasses or named tuples.
  prefer: @dataclass(frozen=True) class Money:
  avoid: @dataclass class Money:
- [type-ports-as-protocols] When a dependency needs only a few methods, type it with a `typing.Protocol` instead of a base class its implementations inherit.
  prefer: class InvoiceStore(Protocol): def save(self, invoice: Invoice) -> None: ...
  avoid: class InvoiceStore(ABC) that every adapter subclasses
- [stream-large-sequences] When processing a large or unbounded sequence, iterate it with a generator instead of building the full list.
  prefer: for row in read_rows(path):
  avoid: rows = list(read_rows(path)); for row in rows:
- [fail-fast-on-missing-env-vars] Read a required environment variable with `os.environ["NAME"]` at startup instead of `os.getenv` with a silent fallback.
  prefer: API_KEY = os.environ["API_KEY"]
  avoid: API_KEY = os.getenv("API_KEY", "")
