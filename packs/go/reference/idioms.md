---
surface: architecture
tier: edit
languages: go
---

- [consumer-owns-interface] Define a new interface in the package that consumes it unless the interface itself is a shared protocol.
- [hide-embedded-implementation] Use a named field for an implementation detail in an exported struct to keep its methods out of the public method set.
- [copy-owned-collections] When a slice or map crosses an API that promises independent ownership, copy its mutable contents at the boundary.
  prefer: return slices.Clone(queue.items)
  avoid: return queue.items
- [keep-constructor-result-concrete] When a constructor returns one public implementation, return its concrete type instead of introducing an interface solely for that result.
  prefer: func NewStore() *Store
  avoid: func NewStore() StoreReader
- [avoid-copying-live-locks] When a struct owns a mutex, use pointer receivers for its methods so a method call does not copy the lock.
  prefer: func (cache *Cache) Read(key string) Value
  avoid: func (cache Cache) Read(key string) Value
- [check-uncertain-type-assertions] When an interface value may have more than one concrete type, use a checked type assertion or a type switch.
  prefer: if record, ok := value.(Record); ok { save(record) }
  avoid: save(value.(Record))
- [declared-wire-field-names] When a Go struct defines a serialized contract, declare its wire field names with struct tags instead of relying on Go field names.
  prefer: ID string `json:"id"`
  avoid: ID string
- [typed-durations] When defining a Go API parameter for a duration, use `time.Duration` instead of a number with an implicit unit.
  prefer: func wait(timeout time.Duration)
  avoid: func wait(timeout int)
- [preserve-empty-json-array] When a JSON field promises an empty array and is not omitted, pass a non-nil empty slice to the encoder for that case.
  prefer: Items: []Item{}
  avoid: Items: nil
- [explicit-effectful-initialization] When package initialization needs I/O or can fail, expose an explicit setup function instead of doing that work in `init`.
- [narrow-consumer-interfaces] Declare a consumer interface with only the methods that consumer calls.
  prefer: type invoiceSaver interface { Save(ctx context.Context, invoice Invoice) error }
  avoid: accept the twelve-method InvoiceRepository to call Save
- [group-optional-settings] When a constructor has several optional settings, accept them as functional options or an options struct instead of a growing positional parameter list.
  prefer: NewServer(WithPort(9090), WithLogger(logger))
  avoid: NewServer(9090, "", nil, false)
