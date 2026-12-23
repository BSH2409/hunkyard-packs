---
surface: architecture
tier: edit
languages: php
---

- [replace-shape-arrays-with-dtos] Pass a fixed command or payload shape between your own classes as a DTO instead of an associative array.
  prefer: new CreateInvoice(customerId: $id, lines: $lines)
  avoid: ['customer_id' => $id, 'lines' => $lines]
- [throw-instead-of-false] Signal a failure in new code by throwing an exception, and return `null` only from a lookup that may find nothing.
- [inject-collaborators] Pass collaborators through the constructor instead of resolving them from a service locator inside methods.
  prefer: public function __construct(private InvoiceMailer $mailer) {}
  avoid: app(InvoiceMailer::class)->send($invoice)
- [declare-strict-types] Start each new PHP file with `declare(strict_types=1);`.
- [type-php-signatures] Declare parameter, return and property types in new PHP code, unless a parent class or interface fixes the signature.
  prefer: public function total(Order $order): Money
  avoid: public function total($order)
- [readonly-value-objects] Declare DTOs and value objects with `readonly` properties set through the constructor.
  prefer: public function __construct(public readonly Money $total) {}
  avoid: public function __construct(public Money $total) {}
