---
surface: security
tier: edit
languages: kotlin
---

- [store-tokens-encrypted] Store auth tokens on Android in encrypted storage instead of plain `SharedPreferences`.
- [restrict-webview-scripts] Leave WebView JavaScript disabled unless the loaded content needs it, and restrict navigation in `shouldOverrideUrlLoading`.
- [block-cleartext-traffic] Disable cleartext HTTP in the app's network security configuration.
- [keep-serialized-classes] Add R8 or ProGuard keep rules for serialized and reflection-loaded classes, and test the release build.
