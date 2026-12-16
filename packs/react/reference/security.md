---
surface: security
tier: prompt
---

- [sanitize-dangerous-html] Pass `dangerouslySetInnerHTML` only trusted markup or content sanitized with a tag allowlist at the same call site.
  prefer: dangerouslySetInnerHTML={{ __html: sanitizeHtml(comment.body) }}
  avoid: dangerouslySetInnerHTML={{ __html: comment.body }}
- [allowlist-url-schemes] Allow only explicitly permitted schemes such as `https` when rendering a user-supplied URL in `href` or `src`.
  prefer: href={hasAllowedScheme(profile.website) ? profile.website : undefined}
  avoid: href={profile.website}
- [keep-session-tokens-in-cookies] Store session tokens in `httpOnly` secure cookies instead of `localStorage` or `sessionStorage`.
- [authorize-server-actions] Authenticate the caller and authorize access to the specific record it changes in a Server Action.
- [publish-only-public-env] Expose a value through a client-visible environment prefix such as `NEXT_PUBLIC_` only when every visitor may read it.
