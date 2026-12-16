---
surface: architecture
tier: edit
languages: go
---

- [consumer-owns-interface] Define a new interface in the package that consumes it unless the interface itself is a shared protocol.
- [hide-embedded-implementation] Use a named field for an implementation detail in an exported struct to keep its methods out of the public method set.
- [copy-owned-collections] Copy a slice's or map's mutable contents at a boundary that promises independent ownership.
  prefer: return slices.Clone(queue.items)
  avoid: return queue.items
- [keep-constructor-result-concrete] Return a constructor's one public implementation as its concrete type instead of introducing an interface solely for that result.
  prefer: func NewStore() *Store
  avoid: func NewStore() StoreReader
- [avoid-copying-live-locks] Use pointer receivers for the methods of a struct that owns a mutex, so a method call does not copy the lock.
  prefer: func (cache *Cache) Read(key string) Value
  avoid: func (cache Cache) Read(key string) Value
- [check-uncertain-type-assertions] Use a checked type assertion or a type switch when an interface value may have more than one concrete type.
  prefer: if record, ok := value.(Record); ok { save(record) }
  avoid: save(value.(Record))
- [declared-wire-field-names] Declare wire field names with struct tags instead of relying on Go field names in a struct that defines a serialized contract.
  prefer: ID string `json:"id"`
  avoid: ID string
- [typed-durations] Use `time.Duration` instead of a number with an implicit unit when defining a Go API parameter for a duration.
  prefer: func wait(timeout time.Duration)
  avoid: func wait(timeout int)
- [preserve-empty-json-array] Pass a non-nil empty slice to the encoder for that case when a JSON field promises an empty array and is not omitted.
  prefer: Items: []Item{}
  avoid: Items: nil
- [explicit-effectful-initialization] Expose an explicit setup function instead of doing that work in `init` when package initialization needs I/O or can fail.
- [narrow-consumer-interfaces] Declare a consumer interface with only the methods that consumer calls.
  prefer: type invoiceSaver interface { Save(ctx context.Context, invoice Invoice) error }
  avoid: accept the twelve-method InvoiceRepository to call Save
- [group-optional-settings] Accept a constructor's several optional settings as functional options or an options struct instead of a growing positional parameter list.
  prefer: NewServer(WithPort(9090), WithLogger(logger))
  avoid: NewServer(9090, "", nil, false)
