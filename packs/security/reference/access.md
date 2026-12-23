---
surface: security
tier: prompt
languages: all
---

- [resource-authorization] Check on the server that the caller may perform the requested action on the specific resource they name.
  prefer: authorize(actor, :download, document)
  avoid: requireSignedIn(actor)
- [deny-by-default] Deny access when no policy explicitly permits the operation.
- [verify-webhook-signature] Verify a webhook's signature over the raw request body before parsing or acting on it.
- [scope-tenant-data-access] Filter each query on multi-tenant data by the verified tenant, unless the operation is authorized to cross tenants.
  prefer: invoices.forTenant(authorizedTenant).find(invoiceId)
  avoid: invoices.find(invoiceId)
- [protect-cookie-authenticated-writes] Require the application's CSRF defense on state-changing browser requests authenticated by cookies.
  prefer: POST /billing/address with verified CSRF token
  avoid: POST /billing/address with session cookie alone
- [rotate-session-on-privilege-change] Issue a new session identifier at sign-in and at each privilege change, and invalidate the old one.
- [restrict-session-cookies] Set `Secure` and `HttpOnly` on browser session cookies, with `SameSite=Lax` or stricter unless a cross-site flow needs `None`.
  prefer: Set-Cookie: session=…; Secure; HttpOnly; SameSite=Lax
  avoid: Set-Cookie: session=…
- [hash-passwords-for-storage] Store passwords with a maintained password-hashing function that has per-password salts and a configured work factor.
  prefer: passwordHasher.hash(password)
  avoid: sha256(password)
- [consume-reset-token-once] Consume a password reset token in the same atomic step as the reset, and reject an expired or already used one.
- [rate-limit-auth-attempts] Count sign-in attempts per account and per client address, in a store that all instances share.
  prefer: sharedLimiter.hit(accountKey); sharedLimiter.hit(addressKey)
  avoid: instanceLimiter.hit(accountKey)
- [revoke-session-on-logout] Invalidate the session on the server at logout, so that a copied cookie or token stops working.
- [verify-jwt-claims] Verify a JWT's signature with the expected algorithm, and check its expiry, issuer, and audience, before trusting its claims.
  prefer: decode(token, key, algorithms=["RS256"], audience=API_AUDIENCE, issuer=ISSUER)
  avoid: decode(token, options={"verify_signature": False})
