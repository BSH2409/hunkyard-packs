---
surface: architecture
tier: edit
languages: go
---

- [consumer-owns-interface] Define a new interface in the package that consumes it unless the interface itself is a shared protocol.
- [hide-embedded-implementation] Name the field that holds an implementation detail in an exported struct instead of embedding it, so that its methods stay out of the public API.
  prefer: type Store struct { mutex sync.Mutex }
  avoid: type Store struct { sync.Mutex }
- [copy-owned-collections] Copy a slice or map at a boundary that promises callers their own copy.
  prefer: return slices.Clone(queue.items)
  avoid: return queue.items
- [keep-constructor-result-concrete] Return a constructor's one public implementation as its concrete type instead of introducing an interface solely for that result.
  prefer: func NewStore() *Store
  avoid: func NewStore() StoreReader
- [avoid-copying-live-locks] Use pointer receivers on a struct that holds a mutex, so that a method call does not copy the lock.
  prefer: func (cache *Cache) Read(key string) Value
  avoid: func (cache Cache) Read(key string) Value
- [check-uncertain-type-assertions] Use a checked type assertion or a type switch when an interface value may have more than one concrete type.
  prefer: record, ok := value.(Record); if !ok { return errUnexpectedType }
  avoid: record := value.(Record)
- [declared-wire-field-names] Declare the wire field names of a serialized struct with struct tags instead of relying on its Go field names.
  prefer: ID string `json:"id"`
  avoid: ID string
- [typed-durations] Use `time.Duration` instead of a number with an implicit unit when defining a Go API parameter for a duration.
  prefer: func wait(timeout time.Duration)
  avoid: func wait(timeout int)
- [preserve-empty-json-array] Initialize a slice field that promises clients a JSON array to an empty slice, because a nil slice encodes as `null`.
  prefer: Items: []Item{}
  avoid: Items: nil
- [explicit-effectful-initialization] Put package setup that does I/O or can fail in an explicit function instead of `init`.
- [narrow-consumer-interfaces] Declare a consumer interface with only the methods that consumer calls.
  prefer: type invoiceSaver interface { Save(ctx context.Context, invoice Invoice) error }
  avoid: type invoiceStore interface { Save(…) error; Delete(…) error; List(…) ([]Invoice, error) }
- [group-optional-settings] Accept a constructor's several optional settings as functional options or an options struct instead of a growing positional parameter list.
  prefer: NewServer(WithPort(9090), WithLogger(logger))
  avoid: NewServer(9090, "", nil, false)
