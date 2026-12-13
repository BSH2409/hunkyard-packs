---
surface: architecture
tier: edit
languages: all
paths: *.dart, **/*.dart
---

- [handle-null-without-bang] Handle a nullable value with `?.`, `??`, a null check, or a pattern instead of `!` unless null there is a programming error.
  prefer: final name = user?.name ?? 'Guest';
  avoid: final name = user!.name;
- [check-mounted-after-await] After an `await` in a widget, check `context.mounted` before using its `BuildContext`.
  prefer: await save(); if (!context.mounted) return; Navigator.of(context).pop();
  avoid: await save(); Navigator.of(context).pop();
- [await-or-mark-unawaited] Await each `Future` or wrap an intentional fire-and-forget call in `unawaited()`.
- [catch-with-on-clauses] Catch exceptions with typed `on` clauses instead of a bare `catch (e)`, and leave `Error` subtypes uncaught.
  prefer: on SocketException catch (error)
  avoid: catch (e)
- [limit-late-fields] Declare a field `late` only when every path initializes it before first use, and otherwise make it nullable or set it in the constructor.
- [use-const-constructors] Declare constructors `const` when all fields are final, and instantiate widgets with `const` where their arguments allow.
- [return-unmodifiable-collections] Return unmodifiable collections from public APIs.
  prefer: List<Item> get items => List.unmodifiable(_items);
  avoid: List<Item> get items => _items;
- [use-package-imports] Import code from other features or layers with `package:` URIs instead of relative `../` paths.
- [regenerate-instead-of-editing] Change generated `.g.dart` and `.freezed.dart` files by editing their annotated source and rerunning the generator.
- [keep-domain-flutter-free] Keep domain-layer code free of `package:flutter` and data-layer imports.
