# Approach: Standalone protocol library

## Source

**Repositories:** [node-saml/passport-saml](https://github.com/node-saml/passport-saml), [panva/openid-client](https://github.com/panva/openid-client)

**Files read:** passport-saml: `src/strategy.ts`, `src/multiSamlStrategy.ts`; node-saml: `src/saml.ts`; openid-client: `examples/oidc.ts`, `examples/passport.ts`

**Why selected:** passport-saml is the standard SAML SP for Node.js; openid-client is the reference OIDC client. Both exemplify protocol-first libraries that the app wires into middleware and routes.

## Architecture

**Approach in one sentence:** The library handles protocol (AuthnRequest, token exchange, validation); you wire middleware and routes. No framework owns auth — you integrate via Passport strategy or direct function calls.

**Key abstractions:**

- **Strategy / SAML instance (passport-saml):** Passport strategy delegates to a `SAML` instance. Routes `req.query`/`req.body` to the right node-saml methods; maps results to `done(err, user)`. `MultiSamlStrategy` creates a new SAML per request via `getSamlOptions(req, done)` for multi-IdP.
- **Configuration / discovery (openid-client):** Holds ServerMetadata, ClientMetadata, client auth. Created via `discovery(issuerUrl, clientId, clientSecret)` or manual config. `buildAuthorizationUrl` and `authorizationCodeGrant` are stateless helpers.
- **CacheProvider (SAML):** Pluggable store for request IDs used in InResponseTo validation. Must be shared across processes for multi-instance deployments.
- **Profile:** Normalized user object from assertions (nameID, attributes, sessionIndex) or token claims.

## Essential Code Pattern

```typescript
// passport-saml: src/strategy.ts - authenticate() routing logic
if (req.query?.SAMLResponse || req.query?.SAMLRequest) {
  this._saml
    .validateRedirectAsync(req.query, originalQuery)
    .then(validateCallback)
    .catch((err) => this.error(err));
} else if (req.body?.SAMLResponse) {
  this._saml
    .validatePostResponseAsync(req.body)
    .then(validateCallback)
    .catch((err) => this.error(err));
} else {
  const requestHandler = {
    "login-request": async () => {
      const RelayState = req.query?.RelayState || req.body?.RelayState;
      const host = req.headers?.host;
      if (this._saml.options.authnRequestBinding === "HTTP-POST") {
        const data = await this._saml.getAuthorizeFormAsync(RelayState, host);
        req.res?.send(data);
      } else {
        this.redirect(await this._saml.getAuthorizeUrlAsync(RelayState, host, options));
      }
    },
    // ...
  }[options.samlFallback];
  requestHandler();
}
```

```typescript
// openid-client: examples/oidc.ts
let config = await client.discovery(server, clientId, clientSecret)
let code_verifier = client.randomPKCECodeVerifier()
let code_challenge = await client.calculatePKCECodeChallenge(code_verifier)
let parameters = {
  redirect_uri,
  scope: 'openid email',
  code_challenge,
  code_challenge_method: 'S256',
}
let redirectTo = client.buildAuthorizationUrl(config, parameters)
// redirect user to redirectTo.href

// callback handler:
let tokens = await client.authorizationCodeGrant(config, getCurrentUrl(), {
  pkceCodeVerifier: code_verifier,
  expectedNonce: nonce,
  idTokenExpected: true,
})
let claims = tokens.claims()!
let userInfo = await client.fetchUserInfo(config, access_token, sub)
```

## Integration Pattern

**passport-saml:** Configure strategy with `callbackUrl`, `entryPoint`, `issuer`, `idpCert` (and optionally `privateKey`, `decryptionPvk`). Register: `passport.use(new SamlStrategy(options, signonVerify, logoutVerify))`. Login: `GET /login` → `passport.authenticate("saml")` → redirect to IdP or POST form. Callback: `POST /login/callback` with `body-parser.urlencoded({ extended: false })` → `passport.authenticate("saml", { failureRedirect })` → `validatePostResponseAsync` → signon verify callback → `done(null, user)` → session. SP connects to IdP via `entryPoint`; IdP metadata is configured manually.

**openid-client:** Call `discovery(issuerUrl, clientId, clientSecret)` once at startup; keep Configuration. Login: generate `code_verifier`, `code_challenge`, `nonce`/`state`, store in session, call `buildAuthorizationUrl(config, params)`, redirect. Callback: read session, call `authorizationCodeGrant(config, currentUrl, { pkceCodeVerifier, expectedNonce, idTokenExpected })`. Use `tokens.claims()` and `fetchUserInfo` for identity. Session and redirect handling are app responsibility; Passport integration is available via `openid-client/passport`.

**Request flow:** Request → route matches `/login` or `/callback` → middleware/strategy runs → library generates request or validates response → app creates session and redirects.

## Implementation Roadmap

1. **SAML:** Implement core SAML class: AuthnRequest XML, deflate/base64, redirect URL or POST form.
2. **SAML:** Add AuthnResponse handling: base64 decode, signature check, assertion parsing, timestamp/audience checks.
3. **SAML:** Add InResponseTo validation with a cache provider (shared store for multi-instance).
4. **SAML:** Add logout: LogoutRequest/LogoutResponse generation and validation.
5. **SAML:** Wrap in Passport strategy: route by `SAMLRequest`/`SAMLResponse`, call the right SAML methods.
6. **OIDC:** Call `discovery()`, implement login route (PKCE + nonce/state, build auth URL, redirect).
7. **OIDC:** Implement callback route: read session, call `authorizationCodeGrant`, use claims and UserInfo.
8. Add metadata generation (SAML) and optional multi-IdP support.

## MVP Scope

**Build in v1 (SAML):** Single IdP, HTTP-Redirect AuthnRequest, HTTP-POST response. Required: `callbackUrl`, `issuer`, `idpCert`, signon verify callback.

**Build in v1 (OIDC):** Discovery, authorization URL, callback with PKCE, token exchange, ID token claims, UserInfo.

**Defer to v2:** MultiSamlStrategy, SLO, encrypted assertions, InResponseTo validation (if single-instance), metadata signing, JAR/PAR/JARM, refresh tokens.

## What's Non-Obvious

- passport-saml: The strategy handles both login and logout in one `authenticate()` call by inspecting `SAMLRequest` vs `SAMLResponse` and `loggedOut`; logout verification compares `req.user` with the logout profile.
- openid-client: Most logic lives in oauth4webapi; openid-client adds discovery, Configuration, and OIDC helpers. `supportsPKCE()` drives whether `state`/`nonce` are required.

## Strengths and Weaknesses

**Strongest at:** Full protocol control, no framework lock-in, SAML 2.0 SP flows, signature verification, multi-IdP via `getSamlOptions`, spec-compliant OIDC, issuer discovery, PKCE, broad runtime support.

**Weakest at:** App must wire session, CSRF, and callback routing. Multi-instance SAML needs shared CacheProvider. No built-in IdP metadata discovery. openid-client has no built-in session handling.
