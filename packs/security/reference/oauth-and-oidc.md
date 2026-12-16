---
surface: security
tier: prompt
languages: all
---

- [authorization-code-with-pkce] Use the authorization code grant with a per-request `S256` PKCE challenge instead of the implicit grant, the password grant or the `plain` method.
  prefer: response_type=code&code_challenge=<base64url(sha256(verifier))>&code_challenge_method=S256
  avoid: response_type=token, or grant_type=password
- [bind-oauth-state-to-session] Reject an OAuth callback whose `state` is missing or differs from the single-use value stored in the user's session for that authorization request, before exchanging the code.
  prefer: if not compare_digest(session.pop("oauth_state", ""), request.args.get("state", "")): abort(400)
  avoid: token = exchange_code(request.args["code"])
- [match-redirect-uri-exactly] Compare `redirect_uri` with the client's registered values by exact string equality at an authorization server unless only the port of a native app's loopback URI differs.
  prefer: if redirect_uri not in client.registered_redirect_uris: reject()
  avoid: if redirect_uri.startswith(client.redirect_base): accept()
- [key-accounts-on-issuer-and-subject] Key a federated user on the `iss` and `sub` claim pair instead of `email`, `preferred_username` or another claim the provider lets users or tenant admins change.
  prefer: users.find_by(issuer: claims["iss"], subject: claims["sub"])
  avoid: users.find_by(email: claims["email"])
- [link-federated-identity-after-authentication] Require the user to sign in to the existing local account before attaching a federated identity to it instead of linking on a matching email address.
- [accept-only-access-tokens-for-this-api] Accept at a resource server only access tokens whose audience names this API, and reject ID tokens and tokens issued for another audience.
  prefer: verify(token, audience=API_IDENTIFIER, typ="at+jwt")
  avoid: verify(id_token, audience=CLIENT_ID)
- [check-scope-per-operation] Check that the access token's scope permits the requested operation at each resource server endpoint instead of treating any valid token as full access.
  prefer: require_scope(token, "invoices:write")
  avoid: if token.valid: update_invoice()
- [public-clients-without-secrets] Register single-page, mobile and desktop applications as public clients that use PKCE instead of embedding a `client_secret` in the bundle, binary or client-side environment file.
- [keep-browser-tokens-in-backend] Keep access and refresh tokens in a backend-for-frontend behind a `Secure`, `HttpOnly` session cookie instead of `localStorage`, `sessionStorage` or a script-readable cookie when a browser app handles personal or business data.
- [check-id-token-nonce] Reject an ID token whose `nonce` claim differs from the per-request value stored in the user's session when the OpenID Connect request sent one.
- [redeem-authorization-code-once] Redeem an authorization code once, atomically, and only when the client, `redirect_uri` and PKCE `code_verifier` match what was recorded when the code was issued.
- [rotate-refresh-tokens] Issue a new refresh token on each refresh for a public client and revoke the whole token family when a superseded one is presented, unless refresh tokens are sender-constrained with DPoP or mTLS.
