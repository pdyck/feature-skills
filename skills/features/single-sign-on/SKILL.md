---
name: single-sign-on
description: "Use when implementing Single Sign-On (SSO), enterprise authentication, SAML Service Provider, OIDC Relying Party, or federated identity. Triggers: adding SAML SSO, OIDC login, Okta/Azure AD/Google Workspace integration, enterprise customer auth, IdP integration, federated login, corporate identity provider."
---

# Single Sign-On (SSO)

## Intent

Single Sign-On lets users authenticate once with an Identity Provider (IdP) and access multiple applications without re-entering credentials. This skill covers **application-side** SSO: your app acts as a Service Provider (SAML) or Relying Party (OIDC) that delegates authentication to an external IdP (Okta, Azure AD, Keycloak, Google Workspace, etc.).

## Using This Skill

Before generating an implementation plan, gather this project context:

- **Authentication mechanism** — Current auth (JWT, sessions, OAuth) or greenfield?
- **Framework** — Next.js, Express, Django, Flask, FastAPI, NestJS, etc.
- **IdP landscape** — Which IdPs must you support? (Okta, Azure AD, Google Workspace, Keycloak, custom)
- **Protocol preference** — SAML 2.0, OIDC, or both? (Enterprise often requires SAML; modern IdPs support OIDC)
- **Multi-tenancy** — Single tenant or B2B SaaS with per-customer IdP connections?
- **Existing user model** — How users are stored; need to link IdP identity to local user
- **Session strategy** — JWT, database sessions, or stateless?
- **Scale** — Number of tenants, IdPs, concurrent users

## Scope

- **Language focus:** Researched across TypeScript/Node.js and Python
- **Stack-specific:** No — code patterns are from reference repos, not a target framework
- **Adaptation required:** Map provider config to your framework's routing, session, and user model; adapt connection storage for multi-tenant

## Core Concepts

Every SSO implementation shares these abstractions:

- **Identity Provider (IdP)** — External system that authenticates users (Okta, Azure AD, Keycloak, etc.)
- **Service Provider (SP) / Relying Party (RP)** — Your application that trusts the IdP and receives identity assertions
- **AuthnRequest / Authorization Request** — SP-initiated: your app redirects the user to the IdP with a request
- **Assertion / Token Response** — IdP returns the user's identity (SAML assertion or OAuth code + tokens)
- **Assertion Consumer Service (ACS) / Callback** — Endpoint where the IdP POSTs or redirects the response; your app validates and establishes session
- **Session binding** — After validation, your app creates a local session (cookie, JWT) tied to the IdP identity

The fundamental flow: **redirect to IdP → user authenticates → IdP posts/redirects back → validate response → create session**.

## Approaches

### Approach A: Framework-integrated providers

**Best when:** You use Next.js, Django, or a framework with a mature auth library; you want OIDC/OAuth first, SAML optionally via extension.

**Tradeoffs:** Fast to ship; limited to what the framework supports. SAML often requires a bridge (e.g. boxyhq-saml for NextAuth).

**Key insight:** The framework owns auth routes and session; you configure providers. OIDC is first-class; SAML is often an add-on.

**Reference:** nextauthjs/next-auth, pennersr/django-allauth — see [references/framework-integrated-providers.md](references/framework-integrated-providers.md)

### Approach B: Standalone protocol library

**Best when:** You need direct SAML or OIDC control; you use Express, FastAPI, or a framework without a built-in auth layer; you want full protocol control.

**Tradeoffs:** More wiring; you own session, CSRF, and callback routing. No framework lock-in; works with any stack.

**Key insight:** The library handles protocol (AuthnRequest, token exchange, validation); you wire middleware and routes. Passport (Node) and similar patterns provide strategy-based integration.

**Reference:** node-saml/passport-saml, panva/openid-client — see [references/standalone-protocol-library.md](references/standalone-protocol-library.md)

### Approach C: SSO-as-a-service (SAML-to-OAuth proxy)

**Best when:** You have many enterprise customers with SAML IdPs; you want to avoid implementing SAML in every app; you prefer OAuth/OIDC integration.

**Tradeoffs:** Adds a service to run or host; apps integrate as OAuth clients. Centralizes IdP complexity; good for multi-tenant B2B SaaS.

**Key insight:** A proxy (e.g. Jackson/Polis) sits between IdPs and your app. It speaks SAML to IdPs and OAuth to your app. Your app never touches SAML.

**Reference:** boxyhq/jackson — see [references/sso-as-a-service.md](references/sso-as-a-service.md)

### Approach D: Strategy + pipeline backend

**Best when:** You use Django or Flask; you need SAML with multi-IdP support; you want a pluggable pipeline (social_details → social_uid → create_user).

**Tradeoffs:** Heavy configuration (SP + IdP certs, org metadata); python3-saml dependency. Flexible attribute mapping and multi-IdP.

**Key insight:** Backend + Strategy + Pipeline pattern: the backend handles protocol; the strategy provides request/session; the pipeline controls user creation and linking.

**Reference:** python-social-auth/social-core — see [references/strategy-pipeline-backend.md](references/strategy-pipeline-backend.md)

## Decision Framework

1. **Do you already use a framework with built-in OAuth/OIDC?** (Next.js, Django)
   - Yes → **Framework-integrated providers** (Approach A). Add SAML via boxyhq-saml or similar if needed.

2. **Do you need direct SAML or OIDC without framework auth?**
   - Yes → **Standalone protocol library** (Approach B). Choose passport-saml / node-saml for SAML, openid-client for OIDC.

3. **Do you have many enterprise customers with SAML IdPs and want to avoid SAML in-app?**
   - Yes → **SSO-as-a-service** (Approach C). Run Jackson/Polis or similar; integrate apps as OAuth clients.

4. **Do you use Django/Flask and need SAML with multi-IdP?**
   - Yes → **Strategy + pipeline backend** (Approach D). Use python-social-auth or django-allauth.

| Scenario | Recommended approach |
|----------|---------------------|
| Next.js app, OIDC with Keycloak/Okta | Framework-integrated (NextAuth) |
| Django app, OAuth + SAML | Framework-integrated (django-allauth) |
| Express app, SAML only | Standalone (passport-saml) |
| Any stack, OIDC only, full control | Standalone (openid-client) |
| B2B SaaS, many SAML IdPs | SSO-as-a-service (Jackson) |
| Django/Flask, SAML, multi-IdP | Strategy + pipeline (python-social-auth) |

## Implementation Roadmap

1. **Schema / connection config** — Store IdP metadata (entity ID, SSO URL, certs) and SP config (entity ID, ACS URL, certs). For multi-tenant, key by tenant/org.
2. **Core protocol handler** — AuthnRequest/Authorization URL generation; response validation (signature, audience, timestamps); token/assertion parsing.
3. **Callback endpoint** — ACS/callback route that receives IdP response, validates, extracts identity, and creates session.
4. **Session binding** — Map IdP identity to local user (lookup or create); set session cookie or JWT.
5. **Login initiation** — Route that redirects to IdP (SP-initiated) or handles IdP-initiated flow if required.
6. **Logout (optional)** — SLO if IdP supports it; local session invalidation.
7. **Metadata** — SP metadata endpoint for IdP configuration; IdP metadata import.

Approach-specific roadmaps with more detail live in the reference files.

## Universal Implementation Notes

### Always (regardless of approach)

- **Validate signatures** — SAML assertions and OIDC tokens must be cryptographically verified.
- **Check audience and issuer** — Prevent token/assertion misuse.
- **Use HTTPS** — All SSO endpoints must be served over TLS.
- **Store PKCE/state/nonce** — For OIDC, store code_verifier and state in session; validate on callback.
- **InResponseTo (SAML)** — Validate that the response matches a sent request; use a cache for request IDs in multi-instance deployments.
- **Link IdP identity to user** — Use a stable identifier (nameID, sub) and map to your user model.

### Conditional

- **Multi-tenant** — Key connections by tenant/org; resolve IdP from tenant context or `idp_hint`.
- **IdP-initiated** — If IdP sends user without prior AuthnRequest, validate RelayState and have a fallback for tenant resolution.
- **SLO** — If IdP supports Single Logout, implement LogoutRequest/LogoutResponse handling.
- **SCIM** — If using Jackson or similar, consider directory sync for provisioning.

## Anti-Patterns

- **Skipping signature validation** — Never trust assertions/tokens without verification. Fix: Use library validation; never parse without checking signatures.
- **Storing secrets in code** — IdP certs and client secrets belong in env or secrets store. Fix: Load from config; support rotation.
- **Single ACS for multi-IdP without RelayState** — Multiple IdPs sharing one ACS need RelayState to identify the IdP. Fix: Encode IdP name in RelayState; parse on callback.
- **In-memory request ID cache in multi-instance** — InResponseTo validation fails if each instance has its own cache. Fix: Use shared store (Redis, DB).
- **Hardcoding IdP URLs** — IdPs change endpoints. Fix: Use metadata or config; support discovery where available.

## Research Trail

Surveyed 20+ repos via GitHub search, web discovery, and code search. Deep-dived 6 repositories: next-auth, passport-saml, jackson, python-social-auth, openid-client, django-allauth. Queries: "saml sso", "oidc relying party", "single sign on", framework-specific (NextAuth, django-allauth). Languages: TypeScript/Node.js, Python.
