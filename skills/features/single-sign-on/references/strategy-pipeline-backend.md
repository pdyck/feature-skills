# Approach: Strategy + pipeline backend

## Source

**Repository:** [python-social-auth/social-core](https://github.com/python-social-auth/social-core)

**Files read:** `social_core/backends/saml.py`, `social_core/backends/base.py`, `social_core/strategy.py`, `social_core/actions.py`, `social_core/pipeline/__init__.py`, `social_core/pipeline/social_auth.py`, `social_core/pipeline/user.py`, `social_django/views.py`, `social_django/urls.py`

**Why selected:** python-social-auth is the standard SAML backend for Django/Flask. It uses a Strategy + Pipeline pattern that separates protocol handling (backend) from framework (strategy) and user creation (pipeline).

## Architecture

**Approach in one sentence:** SAML is implemented as a `BaseAuth` backend that delegates low-level SAML to python3-saml (OneLogin), uses Strategy/Storage for framework-agnostic logic, and plugs into Django via `social-app-django` views and URLs.

**Key abstractions:**

- **BaseAuth:** Base provider; defines `auth_url()`, `auth_complete()`, `get_user_id()`, `get_user_details()`, and runs the pipeline.
- **SAMLIdentityProvider:** IdP config wrapper; `get_user_permanent_id()`, `get_user_details()`, `get_attr()`; maps SAML attributes to user fields via OID/URN fallbacks.
- **SAMLAuth:** SP backend; `get_idp()`, `generate_saml_config()`, `_create_saml_auth()`; uses `OneLogin_Saml2_Auth` for protocol handling.
- **BaseStrategy:** Framework-agnostic request/session/settings; `get_backend()`, `authenticate()`, `redirect()`, `request_data()`.
- **Pipeline:** Ordered functions (social_details → social_uid → auth_allowed → social_user → get_username → create_user → associate_user → load_extra_data → user_details).

## Essential Code Pattern

```python
# social_core/backends/saml.py - auth_complete
def auth_complete(self, *args, **kwargs):
    try:
        relay_state_str = self.strategy.request_data()["RelayState"]
    except KeyError:
        idp_name = None
    else:
        relay_state = self.parse_relay_state(relay_state_str)
        idp_name = relay_state.get("idp")

    if not idp_name:
        raise AuthInvalidParameter(self, "RelayState.idp")

    idp = self.get_idp(idp_name)
    auth = self._create_saml_auth(idp)
    try:
        auth.process_response()
    except OneLogin_Saml2_Error as error:
        raise AuthFailed(self, f"SAML login failed: {error}") from error

    attributes = auth.get_attributes()
    attributes["name_id"] = auth.get_nameid()
    self._check_entitlements(idp, attributes)
    response = {
        "idp_name": idp_name,
        "attributes": attributes,
        "session_index": auth.get_session_index(),
    }
    kwargs.update({"response": response, "backend": self})
    return self.strategy.authenticate(*args, **kwargs)
```

## Integration Pattern

**Django:** Include `social_django.urls` (namespace `social`). URLs: `login/<backend>/` (begin), `complete/<backend>/` (complete), `disconnect/<backend>/`. The `@psa(redirect_uri)` decorator loads `DjangoStrategy` and the backend, then `do_auth` / `do_complete` call `backend.start()` or `backend.complete()`.

**Flow:** `start()` redirects to `auth_url()` (IdP SSO URL). IdP POSTs to the same `complete` URL; `auth_complete()` parses RelayState, validates the response via python3-saml, builds `response`, and runs `strategy.authenticate()` → pipeline → `login(request, user)`.

**RelayState:** JSON `{"idp": "testshib", "next": "/home"}` because multiple IdPs share one ACS URL; the IdP name is carried there. User IDs are prefixed with the IdP name (`idp:uid`) so the same user from different IdPs stays distinct.

**Request flow:** Request → route matches `login/saml/` or `complete/saml/` → `@psa` loads strategy and backend → `do_auth` or `do_complete` → `auth_url()` or `auth_complete()` → pipeline → `login(request, user)`.

## Implementation Roadmap

1. Add python3-saml and define SP config (entity ID, cert, key, org info, contacts).
2. Implement `SAMLIdentityProvider` with attribute mapping and `get_user_permanent_id()`.
3. Implement `SAMLAuth` with `auth_url()`, `auth_complete()`, `get_user_id()`, `get_user_details()`.
4. Implement Strategy/Storage for request/session and user storage.
5. Wire pipeline (social_details, social_uid, auth_allowed, social_user, create_user, associate_user, etc.).
6. Add framework views/URLs that load strategy, backend, and call `do_auth` / `do_complete`.

## MVP Scope

**Build in v1:** SP-only, single IdP, basic attribute mapping (email, name), no SLO, no entitlements.

**Defer to v2:** Multi-IdP, SLO, certificate rollover, IdP-initiated flows, entitlements check, eduPerson/federation support.

## What's Non-Obvious

- RelayState is JSON because multiple IdPs share one ACS URL; the IdP name is carried there.
- User IDs are prefixed with the IdP name (`idp:uid`) so the same user from different IdPs stays distinct.
- IdP-initiated flow only works with a single IdP unless RelayState is used.

## Strengths and Weaknesses

**Strongest at:** Multi-IdP support, flexible attribute mapping (OID/URN fallbacks), eduPerson/federation support, extensible `_check_entitlements()` and `get_idp()` for custom logic, Strategy/Storage pattern for framework portability.

**Weakest at:** Heavy configuration (SP + IdP certs, org metadata, contacts), python3-saml/xmlsec dependency and build issues, IdP-initiated flow only works with a single IdP unless RelayState is used.
