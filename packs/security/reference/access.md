---
surface: security
tier: prompt
languages: all
---

- [resource-authorization] When a caller supplies a resource ID, check permission for the requested action on that resource server-side.
  prefer: authorize(actor, :download, document)
  avoid: requireSignedIn(actor)
- [deny-by-default] Deny access when no policy explicitly permits the operation.
- [verify-webhook-signature] When accepting signed webhooks, verify the signature over the provider’s specified bytes before processing the event.
- [scope-tenant-data-access] When a datastore serves multiple tenants, scope data access to the verified tenant context unless the operation explicitly authorizes cross-tenant access.
  prefer: invoices.forTenant(authorizedTenant).find(invoiceId)
  avoid: invoices.find(invoiceId)
- [protect-cookie-authenticated-writes] Require the application’s CSRF defense on state-changing browser requests authenticated by cookies.
  prefer: POST /billing/address with verified CSRF token
  avoid: POST /billing/address with session cookie alone
- [rotate-session-on-privilege-change] Replace a session identifier when authentication or privilege changes and invalidate its predecessor.
- [restrict-session-cookies] Set Secure and HttpOnly on browser session cookies with the least permissive SameSite mode compatible with the sign-in flow.
  prefer: Secure; HttpOnly; SameSite=Lax for same-site sign-in
  avoid: A session cookie with default attributes
- [hash-passwords-for-storage] When storing passwords, use a maintained password-hashing implementation with per-password salts and a configured work factor.
  prefer: passwordHasher.hash(password)
  avoid: sha256(password)
- [consume-reset-token-once] When accepting a password reset token, reject expired tokens and consume a valid token atomically with the successful reset.
- [rate-limit-auth-attempts] Apply shared rate limits to authentication attempts when multiple instances can accept them.
  prefer: sharedLimiter.allow(accountKey)
  avoid: instanceLimiter.allow(accountKey)
- [revoke-session-on-logout] On logout, invalidate the authenticated session at the server-side verification boundary.
- [verify-jwt-claims] When accepting a JWT, verify its signature with the expected algorithm and check its expiry, issuer, and audience before trusting its claims.
  prefer: decode(token, key, algorithms=["RS256"], audience=API_AUDIENCE, issuer=ISSUER)
  avoid: decode(token, options={"verify_signature": False})
