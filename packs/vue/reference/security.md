---
surface: security
tier: edit
languages: typescript, javascript
paths: *.vue, **/*.vue
---

- [sanitize-v-html] Bind only trusted or allowlist-sanitized markup with `v-html`.
  prefer: v-html="sanitizeHtml(comment.body)"
  avoid: v-html="comment.body"
- [allowlist-bound-url-schemes] When binding a user-supplied URL to `:href` or `:src`, allow only `http`, `https`, or `mailto` schemes.
- [resolve-trusted-components] Resolve templates and dynamic `:is` components from trusted code instead of user input.
- [bind-styles-as-objects] When a style includes user input, bind an object of allowlisted properties instead of a raw style string.
- [keep-secrets-out-of-vite-env] Keep API keys and tokens out of `VITE_` environment variables, which ship to the browser.
