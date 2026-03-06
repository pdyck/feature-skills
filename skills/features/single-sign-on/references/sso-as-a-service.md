# Approach: SSO-as-a-service (SAML-to-OAuth proxy)

## Source

**Repository:** [boxyhq/jackson](https://github.com/boxyhq/jackson) (also known as Ory Polis)

**Files read:** `README.md`, `lib/jackson.ts`, `lib/nextAuthAdapter.ts`, `pages/api/oauth/authorize.ts`, `pages/api/oauth/saml.ts`, `pages/api/oauth/token.ts`, `npm/src/controller/oauth.ts`, `npm/src/controller/oidc-discovery.ts`

**Why selected:** Jackson is the canonical open-source SAML-to-OAuth proxy. It lets apps integrate as OAuth clients while it speaks SAML (and OIDC) to enterprise IdPs. Ideal for B2B SaaS with many SAML IdPs.

## Architecture

**Approach in one sentence:** Jackson acts as a SAML-to-OAuth proxy: it sits between enterprise IdPs (SAML/OIDC) and apps, turning SAML flows into OAuth 2.0 / OIDC so apps integrate as OAuth relying parties instead of implementing SAML.

**Key abstractions:**

- **ConnectionAPIController:** Manages SAML/OIDC connections (create, update, delete) keyed by tenant/product or clientID.
- **OAuthController:** Runs the OAuth flow: `authorize` (redirect to IdP), `samlResponse` / `oidcAuthzResponse` (handle IdP response), `token` (code exchange), `userInfo` (profile).
- **connectionStore (`saml:config`):** Stores IdP metadata and connection config.
- **sessionStore / codeStore / tokenStore:** OAuth session, authorization codes, and access tokens.
- **SSOHandler:** Resolves connections for multi-IdP and IdP-initiated flows.
- **OidcDiscoveryController:** Serves `/.well-known/openid-configuration` so Jackson can act as an OIDC provider.

## Essential Code Pattern

```typescript
// pages/api/oauth/authorize.ts
const { oauthController } = await jackson();
const requestParams = req.method === 'GET' ? req.query : req.body;
const { redirect_url, authorize_form, error } = await oauthController.authorize(
  requestParams as unknown as OAuthReq
);
if (redirect_url) {
  res.redirect(302, redirect_url);
} else {
  res.setHeader('Content-Type', 'text/html; charset=utf-8');
  res.send(authorize_form);  // SAML POST form when HTTP-POST binding
}
```

```typescript
// pages/api/oauth/saml.ts
const { redirect_url, app_select_form, response_form, error } = await oauthController.samlResponse({
  SAMLResponse, RelayState, idp_hint,
});
if (redirect_url) res.redirect(302, redirect_url);
if (app_select_form) res.send(app_select_form);  // IdP-initiated app picker
if (response_form) res.send(response_form);      // Federated SAML POST to SP
```

## Integration Pattern

**Two modes:**

1. **Hosted service:** Jackson runs as a service. Apps call its HTTP API to manage connections and use its OAuth endpoints.
2. **NPM library (`@boxyhq/saml-jackson`):** Apps embed the library and wire its controllers into their own routes.

**Flow:**

1. **Connection setup:** Create a SAML or OIDC connection via API or SDK:
   ```js
   await connection.createSAMLConnection({ tenant, product, rawMetadata, redirectUrl, defaultRedirectUrl });
   ```
2. **Login:** App redirects to Jackson's authorize endpoint with `tenant`, `product`, `redirect_uri`, `state`, `response_type=code`.
3. **IdP redirect:** Jackson resolves the connection, builds a SAML request or OIDC auth URL, and redirects the user to the IdP.
4. **Callback:** IdP POSTs `SAMLResponse` to Jackson's ACS (`/api/oauth/saml`) or redirects to Jackson's OIDC callback (`/api/oauth/oidc`).
5. **Code exchange:** Jackson validates the response, issues an auth code, and redirects to the app's `redirect_uri` with `code` and `state`.
6. **Token:** App exchanges `code` for an access token via `POST /api/oauth/token` with `client_id` (or `tenant=...&product=...`), `client_secret`, `code`, `redirect_uri`, `grant_type=authorization_code`.
7. **Profile:** App calls `GET /api/oauth/userinfo` with the access token.

**Request flow:** App → Jackson authorize → IdP → Jackson callback → Jackson redirects to app with code → App token exchange → App userinfo.

## Implementation Roadmap

1. DB stores for connections, sessions, codes, and tokens.
2. SAML request/response handling (e.g. `@boxyhq/saml20`).
3. OAuth authorize endpoint: resolve connection, build SAML/OIDC request, redirect to IdP.
4. SAML ACS handler: parse and validate response, create auth code, redirect to app.
5. Token endpoint: validate code, issue access token (and id_token for OIDC).
6. OIDC discovery and userinfo endpoints.
7. Connection CRUD API (create/update/delete SAML/OIDC connections).
8. Multi-IdP resolution and IdP-initiated flows.

## MVP Scope

**Build in v1:** Single tenant, single SAML connection, SP-initiated only. Defer: OIDC, IdP-initiated, multi-IdP, SCIM, identity federation, admin UI.

**Defer to v2:** OIDC IdP support, IdP discovery, pre-loaded connections for single-tenant, SCIM directory sync.

## What's Non-Obvious

- `client_id` can be `tenant=X&product=Y`; in that case `client_secret` is often `"dummy"` and checked against `clientSecretVerifier`.
- Jackson issues its own JWT `id_token` when `scope` includes `openid`; it signs with its own keys, not the upstream IdP.
- Identity federation: Jackson can act as a SAML IdP for downstream SPs by generating a new SAML response and POSTing it to the SP.

## Strengths and Weaknesses

**Strongest at:** SAML-to-OAuth translation, multi-tenant tenant/product model, dual deployment (hosted service + NPM library), SCIM directory sync, OIDC IdP support, IdP discovery, pre-loaded connections for single-tenant setups.

**Weakest at:** Large, complex codebase; identity federation in enterprise-only code; IdP-initiated flow behind feature flag; heavy use of dynamic imports for ESM dependencies.
