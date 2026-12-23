---
surface: architecture
tier: edit
languages: all
paths: *.dart, **/*.dart
---

- [await-or-mark-unawaited] Await or return each `Future`, or wrap an intentional fire-and-forget call in `unawaited()`.
- [catch-with-on-clauses] Catch expected exceptions with typed `on` clauses, keeping a bare `catch (e)` for handlers that rethrow or sit at the app's top level.
  prefer: on SocketException catch (error)
  avoid: catch (e)
- [handle-null-without-bang] Handle a nullable value with `?.`, `??`, a null check, or a pattern instead of `!` unless null there is a programming error.
  prefer: final name = user?.name ?? 'Guest';
  avoid: final name = user!.name;
- [check-mounted-after-await] Check `context.mounted` before using a widget's `BuildContext` after an `await`.
  prefer: await save(); if (!context.mounted) return; Navigator.of(context).pop();
  avoid: await save(); Navigator.of(context).pop();
- [limit-late-fields] Declare a field `late` only when every path initializes it before first use, and otherwise make it nullable or set it in the constructor.
- [use-const-constructors] Declare a constructor `const` when the class allows it, and create widgets with `const` where their arguments are constant.
- [return-unmodifiable-collections] Return an unmodifiable view of an internal collection from a public API.
  prefer: List<Item> get items => UnmodifiableListView(_items);
  avoid: List<Item> get items => _items;
- [use-package-imports] Import code from other features or layers with `package:` URIs instead of relative `../` paths.
- [regenerate-instead-of-editing] Change generated `.g.dart` and `.freezed.dart` files by editing their annotated source and rerunning the generator.
- [keep-domain-flutter-free] Keep domain-layer code free of `package:flutter` and data-layer imports.
