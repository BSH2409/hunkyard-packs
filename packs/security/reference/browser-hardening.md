---
surface: security
tier: prompt
languages: all
---

- [nonce-inline-scripts] Allow inline scripts in a Content Security Policy with per-request nonces, or hashes on static pages, instead of `'unsafe-inline'`.
  prefer: script-src 'self' 'nonce-{requestNonce}'
  avoid: script-src 'self' 'unsafe-inline'
- [pin-cdn-asset-integrity] Add an `integrity` hash and a `crossorigin` attribute when loading a fixed version of a script or stylesheet from a third-party CDN.
  prefer: CDN script tag with integrity="sha384-…" and crossorigin="anonymous"
  avoid: CDN script tag with only a src attribute
- [send-browser-security-headers] Serve HTML responses with HSTS, `X-Content-Type-Options: nosniff`, and a `frame-ancestors` policy suited to the page.
