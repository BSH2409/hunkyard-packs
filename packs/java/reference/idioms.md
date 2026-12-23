---
surface: architecture
tier: edit
languages: java
---

- [inject-through-constructors] Inject the dependencies of new classes through constructor parameters instead of field injection.
  prefer: OrderService(OrderRepository orders) { this.orders = orders; }
  avoid: @Autowired private OrderRepository orders;
- [record-value-types] Declare new value types and DTOs as records in Java 16 or later, unless a framework needs a mutable class.
  prefer: record Money(BigDecimal amount, Currency currency) {}
  avoid: class Money { private final BigDecimal amount; /* getters, equals, hashCode */ }
- [finalize-fields-by-default] Declare fields `final` unless the object, or a framework such as JPA, sets them after construction.
- [copy-returned-collections] Return an unmodifiable copy from a new public method that exposes an internal collection.
  prefer: return List.copyOf(lineItems);
  avoid: return lineItems;
- [unwrap-optional-safely] Read an `Optional` with `map`, `orElse`, or `orElseThrow` instead of calling `get()`.
  prefer: findUser(id).orElseThrow(() -> new UserNotFoundException(id))
  avoid: findUser(id).get()
- [keep-optional-in-returns] Use `Optional` as a return type for results that may be absent, and keep it out of fields and parameters.
  prefer: Optional<User> findByEmail(String email)
  avoid: void notify(Optional<User> user)
- [seal-closed-hierarchies] Declare a closed set of domain variants as a sealed interface, so that a `switch` over it needs no default branch, in Java 21 or later.
  prefer: sealed interface Payment permits Card, Transfer {}
  avoid: interface Payment {}
- [bind-instanceof-patterns] Bind the variable in an `instanceof` pattern instead of casting after the check in Java 16 or later.
  prefer: if (shape instanceof Circle circle)
  avoid: if (shape instanceof Circle) { Circle circle = (Circle) shape; }
- [keep-streams-side-effect-free] Keep stream operations free of side effects, and use a loop when the logic needs them.
  prefer: List<Total> totals = orders.stream().map(Order::total).toList();
  avoid: orders.stream().forEach(order -> totals.add(order.total()));
