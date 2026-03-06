# Approach: Framework-integrated providers

## Source

**Repositories:** [nextauthjs/next-auth](https://github.com/nextauthjs/next-auth), [pennersr/django-allauth](https://github.com/pennersr/django-allauth)

**Files read:** next-auth: `packages/core/src/lib/index.ts`, `packages/core/src/providers/keycloak.ts`, `packages/core/src/lib/actions/callback/index.ts`; django-allauth: `allauth/socialaccount/providers/base/provider.py`, `allauth/socialaccount/internal/flows/login.py`, `allauth/socialaccount/providers/saml/provider.py`

**Why selected:** Next-auth is the dominant OIDC/OAuth solution for Next.js; django-allauth is the standard for Django with OAuth, OIDC, and SAML. Both exemplify framework-owned auth routes with provider configuration.

## Architecture

**Approach in one sentence:** The framework provides auth routes and session handling; you configure providers (OIDC, OAuth, SAML). The framework parses the URL to derive action and provider, then delegates to protocol handlers.

**Key abstractions:**

- **Provider**: Config object with `id`, `name`, `type` (oauth/oidc/email/credentials). Each has signin and callback URLs. OIDC adds `wellKnown`/`issuer` and `nonce`.
- **AuthConfig / ProviderRegistry**: Central config with `providers[]`, callbacks (signIn, redirect, session, jwt), session strategy. Providers are registered and discovered at import time.
- **SocialLogin / Session**: In-memory or persisted object for the user in progress; holds account, user, token, state. Callbacks shape what is stored and exposed.
- **Adapter**: Pluggable behavior for `pre_social_login`, `populate_user`, `is_auto_signup_allowed`. Customizes user creation and linking.

## Essential Code Pattern

```typescript
// next-auth: packages/core/src/lib/index.ts - AuthInternal dispatch
export async function AuthInternal(
  request: RequestInternal,
  authOptions: AuthConfig
): Promise<ResponseInternal> {
  const { action, providerId, method } = request
  // ...
  if (method === "GET") {
    switch (action) {
      case "callback":
        return await actions.callback(request, options, sessionStore, cookies)
      case "signin":
        return render.signin(providerId, error)
      case "session":
        return await actions.session(options, sessionStore, cookies)
      // ...
    }
  } else {
    switch (action) {
      case "callback":
        validateCSRF(action, options.csrfTokenVerified)
        return await actions.callback(request, options, sessionStore, cookies)
      // ...
    }
  }
  throw new UnknownAction(`Cannot handle action: ${action}`)
}
```

```typescript
// next-auth: packages/core/src/providers/keycloak.ts - OIDC provider as thin wrapper
export default function Keycloak(options: OIDCUserConfig<KeycloakProfile>): OIDCConfig {
  return {
    id: "keycloak",
    name: "Keycloak",
    type: "oidc",
    style: { brandColor: "#428bca" },
    options,
  }
}
```

```python
# django-allauth: allauth/socialaccount/internal/flows/login.py - complete_login
def complete_login(request, sociallogin, raises=False):
    pre_social_login(request, sociallogin)
    process = sociallogin.state.get("process")
    if process == AuthProcess.REDIRECT:
        return _redirect(request, sociallogin)
    elif process == AuthProcess.CONNECT:
        return connect(request, sociallogin)
    else:
        return _authenticate(request, sociallogin)  # login or signup
```

## Integration Pattern

**Next-auth:** Single catch-all route at `app/api/auth/[...nextauth]/route.ts`. Both GET and POST call `Auth(reqWithEnvURL(req), config)`. URL path encodes action and provider (e.g. `/api/auth/callback/keycloak`). `init()` parses URL and resolves provider. Session is read via `auth()` in middleware, server components, route handlers. Flow: `signIn("keycloak")` → redirect to IdP → IdP redirects to `/api/auth/callback/keycloak` with code and state → `handleOAuth` exchanges code, validates tokens, runs `handleLoginOrRegister` and callbacks.

**Django-allauth:** `allauth/urls.py` builds provider URL patterns. OAuth2: `{slug}/login/`, `{slug}/login/callback/`. SAML: `saml/<org_slug>/login/`, `acs/`, `acs/finish/`, `metadata/`, `sls/`. Flow: `BaseLoginView.dispatch()` → `provider.redirect_from_request()` → IdP → callback view unstashes state, exchanges token or processes SAML response, builds `SocialLogin` via `sociallogin_from_response()`, then `complete_social_login()` → `flows.login.complete_login()` → `pre_social_login` → `_authenticate` or `process_signup`.

## Implementation Roadmap

1. Define AuthConfig / ProviderRegistry with providers, secret, and callbacks.
2. Implement core `Auth(request, config)` that parses URL into action and providerId, routes to the right handler.
3. Add OAuth/OIDC flow: authorization redirect, callback handler, token exchange, profile resolution.
4. Implement session: JWT encode/decode or adapter-based database sessions.
5. Add CSRF (double-submit cookie) for POST signin/signout/callback.
6. Add framework adapter: map framework request to internal Request, call Auth, map Response back.
7. Add SAML provider (if needed) via extension (e.g. boxyhq-saml for NextAuth) or built-in (django-allauth).

## MVP Scope

**Build in v1:** One OIDC or OAuth provider, callback and signin actions, JWT or DB session, `signIn`/`signOut`/`session` endpoints, `callbacks.signIn` for access control. Single IdP for SAML.

**Defer to v2:** Database adapter (if using JWT), email provider, credentials, WebAuthn, custom pages, multi-IdP SAML, SLO, SCIM.

## What's Non-Obvious

- Next-auth: Session strategy is inferred from adapter — with adapter defaults to `database`, without to `jwt`. OIDC providers are thin wrappers; discovery comes from `wellKnown` or `issuer`.
- django-allauth: OIDC is a generic provider keyed by `provider_id` from `SocialApp.client_id`; one `openid_connect` class serves many IdPs. SAML uses `InResponseTo` as state ID.

## Strengths and Weaknesses

**Strongest at:** Many built-in providers, simple config, strong types, callbacks for access control and session shaping, single catch-all route, unified local + social auth.

**Weakest at:** SAML is often an add-on (NextAuth needs boxyhq-saml); complex enterprise IdP flows (step-up, MFA) require custom handling; framework lock-in.
