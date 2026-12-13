---
surface: frontend
tier: edit
languages: typescript
paths: *.component.ts, **/*.component.ts
---

- [default-to-on-push] Give each new component `ChangeDetectionStrategy.OnPush`.
- [declare-signal-inputs] In Angular 17.1 or later, declare new component inputs and outputs with `input()` and `output()`.
  prefer: user = input.required<User>();
  avoid: @Input() user!: User;
- [derive-with-computed] Derive signal values with `computed` or `linkedSignal` instead of setting a signal inside an `effect`.
  prefer: fullName = computed(() => `${this.first()} ${this.last()}`);
  avoid: effect(() => this.fullName.set(`${this.first()} ${this.last()}`));
- [replace-inputs-instead-of-mutating] In OnPush components, pass a new input object instead of mutating the current one in place.
