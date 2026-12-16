---
surface: frontend
tier: edit
languages: typescript
paths: *.component.ts, **/*.component.ts
---

- [default-to-on-push] Give each new component `ChangeDetectionStrategy.OnPush`.
- [declare-signal-inputs] Declare new component inputs and outputs with `input()` and `output()` in Angular 17.1 or later.
  prefer: user = input.required<User>();
  avoid: @Input() user!: User;
- [derive-with-computed] Derive signal values with `computed` or `linkedSignal` instead of setting a signal inside an `effect`.
  prefer: fullName = computed(() => `${this.first()} ${this.last()}`);
  avoid: effect(() => this.fullName.set(`${this.first()} ${this.last()}`));
- [replace-inputs-instead-of-mutating] Pass a new input object instead of mutating the current one in place in OnPush components.
