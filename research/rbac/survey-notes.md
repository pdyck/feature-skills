# Survey: Role-Based Access Control (RBAC)

## Research Brief
- **Feature:** Role-Based Access Control — checking whether a user/principal can perform an action on a resource
- **Language filter:** TypeScript/JavaScript (research filter, not output constraint)
- **Scope:** Permission checking, role hierarchies, authorization enforcement, attribute-level filtering
- **Key questions:** How do people handle dynamic permissions? Role hierarchies? Where is enforcement done (middleware vs. decorator vs. query-level)? How are permissions stored (code vs. DB)?

## Search Queries Executed
- Web search: "RBAC role-based access control TypeScript library GitHub stars" → Found casbin, casl, accesscontrol, gatehouse-ts, ts-rbac, prisma-rbac
- Web search: "casbin node-casbin RBAC TypeScript" → Confirmed model-conf architecture, PERM metamodel
- Web search: "casl ability authorization JavaScript" → Confirmed ability-based, MongoDB-style conditions
- Web search: "OpenFGA Zanzibar relationship-based access control" → Found ReBAC/Zanzibar approach
- Web search: "oso authorization library TypeScript policy engine" → Found Polar DSL approach (deprecated OSS, now Oso Cloud)
- Web search: "permit.io opal open policy agent" → Found OPA/Rego policy engine approach
- Web search: "accesscontrol onury npm TypeScript" → Confirmed RBAC + attribute grants
- Web search: "cerbos authorization policy engine" → Found external PDP service approach
- Web search: "gatehouse-ts" → Found zero-dep multi-paradigm (RBAC+ABAC+ReBAC) library
- Web search: "next-auth role based access control middleware" → Found middleware/guard pattern in frameworks
- Web search: "NestJS guard decorator authorization" → Found decorator-based enforcement
- Web search: "bitwise permission TypeScript flags" → Found bitflag enum permission pattern
- Web search: "medusa permission role TypeScript" → Found application-level RBAC (Permission, Role, Policy model)
- Code read: CASL AbilityBuilder.ts, PureAbility.ts — ability/rule matching logic
- Code read: Casbin coreEnforcer.ts, rbac_model.conf, defaultRoleManager.ts — model-conf enforcement
- Code read: AccessControl.ts — chainable grant/query API

## Candidates (with classification)

### Authorization Libraries
1. **stalniy/casl** — Ability-based, isomorphic, MongoDB-style conditions, framework-agnostic, `can(action, subject)` API
2. **casbin/node-casbin** — Model-conf approach, PERM metamodel, adapter pattern for storage, role manager for hierarchy
3. **onury/accesscontrol** — Chainable grant API, own/any possession distinction, attribute-level filtering via globs
4. **9Morello/gatehouse-ts** — Zero-dep, multi-paradigm (RBAC+ABAC+ReBAC), policy composition via AND/OR/NOT, evaluation tracing
5. **andiveloper/ts-rbac** — Lightweight, architecture-independent, simple role-permission mapping
6. **SHTO88/complete-rbac** — Super lightweight, simple role→permission check
7. **tensult/role-acl** — Fork of accesscontrol with async conditions

### External Policy Services (PDP pattern)
8. **cerbos/cerbos** — YAML policy engine, external PDP service, CheckResources API, derived roles
9. **osohq/oso** — Polar DSL, embedded policy engine (deprecated OSS, now Oso Cloud)
10. **openfga/js-sdk** — Zanzibar-inspired, ReBAC, relationship tuples, OpenFGA server
11. **permitio/opal** — OPA/Rego policy administration + real-time updates

### Framework-Integrated Patterns
12. **nestjsx/nest-access-control** — NestJS guards + decorators wrapping accesscontrol library
13. **nestjs/nest guards** — Built-in CanActivate interface, @Roles decorator, Reflector metadata
14. **next-auth/authjs** — JWT callback enrichment, middleware-based route protection
15. **warrant-dev/warrant-express-middleware** — Express middleware wrapping external authorization API

### Application-Level Implementations
16. **ghostfolio/ghostfolio** — NestJS + Prisma, user roles with access grants
17. **medusajs/medusa** — Permission→Policy→Role model, middleware enforcement on admin API
18. **RSC-Labs/medusa-rbac-public** — Plugin adding RBAC to Medusa (Permission, Role, Policy)

### Patterns (not repos)
19. **Bitwise permission flags** — Enum with bit shifts, `has = (perms & flag) === flag`, extremely fast
20. **Database-driven permission tables** — roles/permissions/role_permissions junction tables, queried at runtime

## Clusters Identified

### Cluster A: Ability/Rule-Based (Declarative Rules in Code)
**Repos:** casl, gatehouse-ts, complete-rbac
**Core idea:** Define what a user `can` or `cannot` do using a builder pattern. Rules are arrays of {action, subject, conditions}. Checking is `ability.can(action, subject)`. Rules can be serialized/shared between client and server. Conditions support field-level and instance-level checks.

### Cluster B: Model-Conf / Policy Engine (Configurable Access Model)
**Repos:** casbin/node-casbin, cerbos, oso (deprecated)
**Core idea:** Separate the access control model (RBAC, ABAC, ACL) from the enforcement code. Define request shape, policy shape, and matcher expression in configuration. The enforcer evaluates `enforce(subject, object, action)` against the model + policies. Supports swapping models without code changes.

### Cluster C: Grant-Based with Attribute Filtering
**Repos:** accesscontrol, role-acl
**Core idea:** Grants map role → resource → action:possession → [attributes]. Distinguished between "own" vs "any" possession. Returns not just boolean but also allowed attributes — can filter response data. Chainable API: `ac.can('admin').readAny('profile')`.

### Cluster D: Relationship-Based (Zanzibar/ReBAC)
**Repos:** openfga/js-sdk, permitio/opal
**Core idea:** Permissions derived from relationships stored as tuples: (user, relation, object). "Can user:anne view document:roadmap?" is answered by traversing the relationship graph. Supports complex inheritance (org→team→user, folder→document). External service, not embedded.

### Cluster E: Framework Guards/Middleware (Enforcement Point Pattern)
**Repos:** nestjs guards, next-auth middleware, nest-access-control, warrant-express-middleware
**Core idea:** Authorization enforced at the routing layer via decorators/guards (NestJS) or middleware (Express/Next.js). Typically wraps one of the above approaches. The pattern is: extract user from request → check permission → allow/deny. Framework-specific but the enforcement point pattern is universal.

### Cluster F: Bitwise Permission Flags
**Pattern repos:** Various gists and small libs
**Core idea:** Permissions are powers of 2 stored as a single integer. Checking: `(userPerms & requiredPerm) === requiredPerm`. Combining: `perms = READ | WRITE`. Extremely fast, fits in a single DB column. Limited to ~32-64 distinct permissions.

## Selected for Deep Dive
- **stalniy/casl** (Cluster A) — Most popular ability-based library, isomorphic, excellent API design, real conditions support
- **casbin/node-casbin** (Cluster B) — Most established configurable policy engine, model-conf is unique architecture
- **onury/accesscontrol** (Cluster C) — Clean attribute-filtering approach, own/any distinction is practical
- **openfga/js-sdk + OpenFGA** (Cluster D) — Best Zanzibar implementation, backed by CNCF
- **cerbos/cerbos** (Cluster B variant) — External PDP with YAML policies, derived roles — different from Casbin
- **NestJS guards pattern** (Cluster E) — Most representative framework integration pattern
- **Bitwise flags pattern** (Cluster F) — Important architectural option for simple permission sets
