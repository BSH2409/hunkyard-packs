---
surface: security
tier: edit
languages: all
paths: *.dart, **/*.dart
---

- [store-secrets-in-secure-storage] Store tokens, credentials, and personal data in `flutter_secure_storage` instead of `SharedPreferences` or plain files.
- [treat-dart-defines-as-public] Treat values passed with `--dart-define` as readable by anyone with the app, and keep server secrets behind a backend.
- [validate-webview-navigation] Keep WebView JavaScript disabled unless the content needs it, and validate each navigation request in the navigation delegate.
