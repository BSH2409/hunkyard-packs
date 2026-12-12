---
surface: architecture
tier: edit
languages: java
---

- [record-value-types] In Java 16 or later, declare value types and DTOs as records.
  prefer: record Money(BigDecimal amount, Currency currency) {}
  avoid: a class with private fields, getters, equals, and hashCode for the same data
- [finalize-fields-by-default] Declare fields `final` unless the object reassigns them after construction.
- [copy-returned-collections] Return unmodifiable copies of internal collections from public methods.
  prefer: return List.copyOf(lineItems);
  avoid: return lineItems;
- [unwrap-optional-safely] Read an `Optional` with `map`, `orElse`, or `orElseThrow` instead of calling `get()`.
  prefer: findUser(id).orElseThrow(() -> new UserNotFoundException(id))
  avoid: findUser(id).get()
- [keep-optional-in-returns] Use `Optional` as a return type for results that may be absent, and keep it out of fields and parameters.
  prefer: Optional<User> findByEmail(String email)
  avoid: void notify(Optional<User> user)
- [inject-through-constructors] Inject dependencies through constructor parameters instead of field injection.
  prefer: OrderService(OrderRepository orders) { this.orders = orders; }
  avoid: @Autowired private OrderRepository orders;
- [seal-closed-hierarchies] In Java 17 or later, declare a closed set of domain variants as a sealed interface and switch over it without a default branch.
  prefer: sealed interface Payment permits Card, Transfer {}
  avoid: an open Payment interface checked with instanceof chains
- [bind-instanceof-patterns] Bind the variable in an `instanceof` pattern instead of casting after the check.
  prefer: if (shape instanceof Circle circle)
  avoid: if (shape instanceof Circle) { Circle circle = (Circle) shape; }
- [keep-streams-side-effect-free] Keep stream operations free of side effects, and use a loop when the logic needs them.
  prefer: List<Total> totals = orders.stream().map(Order::total).toList();
  avoid: orders.stream().forEach(order -> totals.add(order.total()));
