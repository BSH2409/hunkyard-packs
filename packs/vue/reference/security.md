---
surface: security
tier: edit
languages: all
paths: *.vue, **/*.vue
---

- [sanitize-v-html] Bind only trusted or allowlist-sanitized markup with `v-html`.
  prefer: v-html="sanitizeHtml(comment.body)"
  avoid: v-html="comment.body"
- [allowlist-bound-url-schemes] Allow only relative paths and expected schemes, such as `https` and `mailto`, when binding a user-supplied URL to `:href` or `:src`.
- [resolve-trusted-components] Resolve templates and dynamic `:is` components from trusted code instead of user input.
- [bind-styles-as-objects] Bind an object of allowlisted properties instead of a raw style string when a style includes user input.
- [keep-secrets-out-of-vite-env] Keep private keys and tokens out of `VITE_` environment variables, which ship to the browser.
