---
surface: security
tier: prompt
---

- [store-tokens-encrypted] Store auth tokens on Android in encrypted storage instead of plain `SharedPreferences`.
- [restrict-webview-scripts] Leave WebView JavaScript disabled unless the loaded content needs it, and restrict navigation in `shouldOverrideUrlLoading`.
- [block-cleartext-traffic] Disable cleartext HTTP in the app's network security configuration, except for named development hosts in debug builds.
- [keep-serialized-classes] Test the release build after adding serialized or reflection-loaded classes, with R8 keep rules for those the library does not cover itself.
