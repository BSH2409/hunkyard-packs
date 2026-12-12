---
surface: security
tier: edit
languages: typescript, javascript
---

- [store-tokens-in-secure-store] In a React Native app, store auth tokens in `expo-secure-store` or the platform keychain instead of `AsyncStorage`.
- [keep-secrets-out-of-bundle] Keep private API keys and signing secrets out of the app bundle, app config, and `EXPO_PUBLIC_` variables.
- [validate-deep-link-params] Validate deep link and push payload parameters against a schema before routing on them or granting access.
- [request-permissions-in-context] Request a device permission when the user first uses the feature that needs it instead of at app launch.
