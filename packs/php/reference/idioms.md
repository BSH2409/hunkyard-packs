---
surface: architecture
tier: edit
languages: php
---

- [declare-strict-types] Start each new PHP file with `declare(strict_types=1);`.
- [type-php-signatures] Declare parameter, return, and property types in new PHP code.
  prefer: public function total(Order $order): Money
  avoid: public function total($order)
- [readonly-value-objects] Declare DTOs and value objects with `readonly` properties set through the constructor.
  prefer: public function __construct(public readonly Money $total) {}
  avoid: public Money $total; with a public setter
- [replace-shape-arrays-with-dtos] When an associative array carries a fixed request, command, or API payload shape, replace it with a DTO class.
  prefer: new CreateInvoice(customerId: $id, lines: $lines)
  avoid: ['customer_id' => $id, 'lines' => $lines]
- [throw-instead-of-false] In new code, signal failures by throwing an exception instead of returning `false` or `null`.
- [inject-collaborators] Pass collaborators through the constructor instead of resolving them from a service locator inside methods.
  prefer: public function __construct(private InvoiceMailer $mailer) {}
  avoid: app(InvoiceMailer::class)->send($invoice)
