---
name: rbac
description: "Use when implementing role-based access control, permissions, or authorization in an application. Triggers: adding user roles, permission checking, protecting routes/resources, controlling what users can see or do, authorization middleware, access control lists, 'who can do what' questions."
---

# Role-Based Access Control (RBAC)

## Intent

Control what authenticated users can do in your application by mapping users to roles and roles to permissions. RBAC answers the question: "Can this user perform this action on this resource?" — and in sophisticated implementations, "which fields of this resource can they see?"

## Scope

- **Language focus:** TypeScript/JavaScript (patterns transferable to any language)
- **Stack-specific:** No — code patterns are from reference repos, not a target framework
- **Adaptation required:** ORM query integration, framework middleware/guard wiring, session/JWT role storage, database schema for roles/permissions

## Core Concepts

Every RBAC implementation, regardless of approach, models these concepts:

1. **Subject** (who): The authenticated user or service making the request. Carries an identity and one or more roles.

2. **Action** (what): The operation being attempted — typically CRUD verbs (`read`, `create`, `update`, `delete`) or domain-specific actions (`publish`, `approve`, `transfer`).

3. **Resource** (on what): The type or instance of thing being acted upon — `Article`, `User`, `Order`, or a specific `article:42`.

4. **Permission Rule**: The mapping that connects subject → action → resource. This is where approaches diverge — rules can be code-defined abilities, configuration-driven policies, relationship tuples, or bitwise flags.

5. **Enforcement Point**: Where in the request lifecycle the check happens — middleware, decorator/guard, service method, or database query layer.

**The fundamental check is always:** `can(subject, action, resource) → boolean`

Whether that's `ability.can('update', article)`, `enforcer.enforce('alice', 'article', 'update')`, `ac.can('editor').updateOwn('article')`, or `fgaClient.check({user, relation, object})` — the shape is identical.

## Approaches

### Approach A: Ability-Based Rules (Declarative, Embedded)

**Best when:** You need instance-level conditions ("user can edit their own posts"), field-level permissions, isomorphic authorization (same rules on client and server), or database query integration ("give me all posts this user can read").

**Tradeoffs:** Flexible and expressive, with database query generation. But no built-in role hierarchy — you implement role→ability mapping yourself. Rules defined in code require deployment to change.

**Reference pattern** (from [stalniy/casl](https://github.com/stalniy/casl)):

```typescript
import { AbilityBuilder, createMongoAbility } from '@casl/ability';

function defineAbilityFor(user) {
  const { can, cannot, build } = new AbilityBuilder(createMongoAbility);

  if (user.role === 'admin') {
    can('manage', 'all');
  } else {
    can('read', 'all');
    can('update', 'Article', ['title', 'description'], { authorId: user.id });
    cannot('delete', 'Article', { published: true });
  }
  return build();
}

// Runtime check
const ability = defineAbilityFor(user);
ability.can('update', articleInstance, 'title'); // instance + field check

// Database query integration (Prisma example)
import { accessibleBy } from '@casl/prisma';
const posts = await prisma.post.findMany({
  where: accessibleBy(ability, 'read').Post
});
```

Key insight: The `accessibleBy` pattern pushes authorization into the database query layer — instead of loading all records and filtering in-memory, it generates a `WHERE` clause from the same rules used for runtime checks. This eliminates N+1 permission problems on list pages.

---

### Approach B: Model-Configuration Engine (Configurable, Embedded)

**Best when:** Your authorization model may evolve (start with RBAC, grow into ABAC), you need the same model across multiple services/languages, or you want to change access control logic without code changes.

**Tradeoffs:** Maximum flexibility — swap from ACL to RBAC to ABAC by changing a config file. But the metamodel (PERM) adds cognitive overhead, and the config language is an extra abstraction to learn and debug.

**Reference pattern** (from [casbin/node-casbin](https://github.com/casbin/node-casbin)):

```conf
# rbac_model.conf — the model IS the architecture
[request_definition]
r = sub, obj, act

[policy_definition]
p = sub, obj, act

[role_definition]
g = _, _

[policy_effect]
e = some(where (p.eft == allow))

[matchers]
m = g(r.sub, p.sub) && r.obj == p.obj && r.act == p.act
```

```typescript
import { newEnforcer } from 'casbin';

const enforcer = await newEnforcer('rbac_model.conf', new DBAdapter());
await enforcer.addRoleForUser('alice', 'admin');

const allowed = await enforcer.enforce('alice', 'document:42', 'read');
```

Key insight: The model file defines request shape, policy format, effect aggregation, and matching expression. `g(r.sub, p.sub)` is a generated function that traverses the role hierarchy graph. Changing this one file switches the entire authorization model. The role manager stores hierarchy as a graph with depth-limited traversal to prevent cycles.

---

### Approach C: Grant-Based with Attribute Filtering

**Best when:** You need to control not just WHETHER a user can access a resource but WHICH FIELDS they can see. Common in APIs where different roles see different response shapes (e.g., admins see `email`, users don't).

**Tradeoffs:** Unique attribute-filtering capability and the own/any distinction is immediately practical. But no instance-level conditions beyond own/any, and no database query integration.

**Reference pattern** (from [onury/accesscontrol](https://github.com/onury/accesscontrol)):

```typescript
import { AccessControl } from 'accesscontrol';

const ac = new AccessControl();
ac.grant('user')
  .readOwn('profile', ['*'])
  .updateOwn('profile', ['*', '!role', '!createdAt'])
  .readAny('article');

ac.grant('admin')
  .extend('user')
  .updateAny('profile')
  .deleteAny('article');

// Check returns Permission with attributes
const permission = ac.can('user').updateOwn('profile');
permission.granted;     // true
permission.attributes;  // ['*', '!role', '!createdAt']

// Filter response to only allowed fields
const safeData = permission.filter(userData);
```

Key insight: The own/any possession distinction (`readOwn` vs `readAny`) bakes resource ownership into the permission model without needing a conditions system. The `.filter(data)` method on the Permission object means the same check that authorizes access also shapes the response data. Attribute patterns use glob notation with negation (`['*', '!password']`).

---

### Approach D: Relationship-Based (ReBAC / Zanzibar)

**Best when:** Permissions follow object hierarchies (org → team → project → resource), you need Google Drive-style sharing ("this document is shared with team X"), you're building a multi-service system needing centralized authorization, or RBAC's flat roles aren't expressive enough.

**Tradeoffs:** Most expressive model — ReBAC is a superset of RBAC. Handles complex hierarchies naturally. But requires running a separate service, every check is a network call, and the relationship modeling is a new skill to learn.

**Reference pattern** (from [OpenFGA](https://github.com/openfga/js-sdk), inspired by Google Zanzibar):

```
// Authorization model (DSL)
type user

type folder
  relations
    define owner: [user]
    define viewer: [user] or owner

type document
  relations
    define parent: [folder]
    define owner: [user]
    define editor: [user] or owner
    define viewer: [user] or editor or viewer from parent
```

```typescript
import { OpenFgaClient } from '@openfga/sdk';

const fga = new OpenFgaClient({ apiUrl, storeId, authorizationModelId });

// Write relationships
await fga.write({ writes: [
  { user: 'user:anne', relation: 'editor', object: 'document:roadmap' },
]});

// Check — traverses relationship graph
const { allowed } = await fga.check({
  user: 'user:anne',
  relation: 'viewer',
  object: 'document:roadmap',
}); // true — editor implies viewer

// List all documents a user can view
const { objects } = await fga.listObjects({
  user: 'user:anne', relation: 'viewer', type: 'document',
});
```

Key insight: `viewer from parent` means "anyone who can view the parent folder can view this document" — permission inheritance through object relationships. Any RBAC system can be modeled as ReBAC (`user:alice` → `member` → `org:acme`), but ReBAC also handles hierarchies and sharing that RBAC cannot. Contextual tuples allow request-scoped relationships without permanent storage.

---

### Approach E: External Policy Decision Point (PDP)

**Best when:** You want policies as code (Git-versioned YAML, PR-reviewed), authorization logic must be language/framework-agnostic, you need audit trails, or policy changes shouldn't require application deployment.

**Tradeoffs:** Clean separation of policy from code, full audit trail, works across any language. But adds infrastructure (a service to run), every check has network latency, and YAML policies have their own learning curve.

**Reference pattern** (from [cerbos/cerbos](https://github.com/cerbos/cerbos)):

```yaml
# policies/document.yaml
apiVersion: api.cerbos.dev/v1
resourcePolicy:
  resource: "document"
  version: "default"
  importDerivedRoles:
    - common_roles
  rules:
    - actions: ["read"]
      roles: ["user"]
      effect: EFFECT_ALLOW
    - actions: ["update", "delete"]
      derivedRoles: ["owner"]
      effect: EFFECT_ALLOW
    - actions: ["update"]
      roles: ["editor"]
      effect: EFFECT_ALLOW
      condition:
        match:
          expr: request.resource.attr.status != "archived"
```

```typescript
import { GRPC } from "@cerbos/grpc";
const cerbos = new GRPC("localhost:3593");

const allowed = await cerbos.isAllowed({
  principal: { id: "user1", roles: ["user"], attr: { department: "eng" } },
  resource: { kind: "document", id: "doc1", attr: { owner: "user1" } },
  action: "update",
});
```

Key insight: Derived roles solve the "owner" problem declaratively — instead of code computing `isOwner = resource.ownerId === user.id`, a derived role definition in YAML expresses `owner when request.resource.attr.owner == request.principal.id`. The `PlanResources` API returns a query plan (condition AST) that can be translated to a database WHERE clause, similar to CASL's accessibleBy but from an external service.

---

### Approach F: Bitwise Permission Flags

**Best when:** You have a fixed, small set of global permissions (< 64), need maximum performance (O(1) checks), want minimal storage (single integer column), and don't need instance-level or resource-specific authorization.

**Tradeoffs:** Fastest possible check, simplest storage. But can't express resource-level conditions, limited to ~32-64 distinct permissions, and adding/removing permissions requires understanding bit operations.

**Reference pattern** (used by Discord, various applications):

```typescript
enum Permission {
  READ         = 1 << 0,  // 1
  WRITE        = 1 << 1,  // 2
  DELETE       = 1 << 2,  // 4
  MANAGE_USERS = 1 << 3,  // 8
  ADMIN        = 1 << 4,  // 16
}

const ROLES = {
  viewer: Permission.READ,
  editor: Permission.READ | Permission.WRITE,
  admin:  Permission.READ | Permission.WRITE | Permission.DELETE | Permission.ADMIN,
};

function hasPermission(userPerms: number, required: Permission): boolean {
  return (userPerms & required) === required;
}

function hasAny(userPerms: number, ...required: Permission[]): boolean {
  const mask = required.reduce((m, p) => m | p, 0);
  return (userPerms & mask) !== 0;
}

// Single integer column in database
// user.permissions = Permission.READ | Permission.WRITE; // stored as 3
```

Key insight: Discord uses this for ~40 permissions stored as a bigint. Role permissions are pre-computed as a single integer — checking is a single bitwise AND. This composes well with role hierarchies: compute the effective permission integer at login and cache it. For simple, fixed permission sets this is dramatically faster and simpler than any rule-evaluation approach.

## Decision Framework

Use these questions to narrow down which approach fits:

1. **How many permissions do you have, and do they vary by resource instance?**
   - < 30 global permissions, no per-instance rules → **Approach F (Bitwise Flags)**
   - Per-instance rules needed ("users edit their own posts") → Continue to #2

2. **Do you need to control which FIELDS a user can see, not just whether they can access a resource?**
   - Yes, API responses should be filtered by role → **Approach C (Grant-Based / AccessControl)**
   - No, boolean allow/deny is sufficient → Continue to #3

3. **Do permissions follow object hierarchies (folders contain documents, orgs contain teams)?**
   - Yes, complex hierarchies with inheritance → **Approach D (ReBAC / Zanzibar)**
   - No, flat resource types with conditions → Continue to #4

4. **Should authorization policy be changeable without deploying application code?**
   - Yes, policies managed by non-developers or across multiple services → **Approach E (External PDP)** or **Approach B (Model-Conf Engine)**
   - No, permissions defined in code is fine → Continue to #5

5. **Do you need the same permission rules to generate database queries (list pages)?**
   - Yes, need `accessibleBy`-style query integration → **Approach A (Ability-Based / CASL)**
   - No, checking one resource at a time is sufficient → **Approach A** or **Approach B** depending on complexity

**Shortcut for common scenarios:**
- **SaaS with admin/editor/viewer roles, resource ownership** → Approach A (Ability-Based)
- **Multi-service system, centralized auth** → Approach D (ReBAC) or Approach E (External PDP)
- **Simple app, 3-5 roles, no instance-level rules** → Approach F (Bitwise Flags)
- **Enterprise, evolving authorization model** → Approach B (Model-Conf Engine)
- **API with different response shapes per role** → Approach C (Grant-Based)

## Universal Implementation Notes

These patterns apply regardless of which approach you choose:

### Enforcement Points

Authorization should be enforced at multiple layers:

```
Request → [Route/Middleware Guard] → [Service Method] → [Database Query]
              ↑ coarse check              ↑ fine check       ↑ data filtering
         "is user authenticated        "can user update    "only return rows
          and has required role?"        THIS article?"     user can read"
```

- **Route-level** (middleware/guard): Coarse-grained. "Does the user have the `editor` role?" Fast, catches obvious violations early.
- **Service-level**: Fine-grained. "Can this user update THIS specific article?" Handles instance-level conditions.
- **Query-level**: Data filtering. "Return only the articles this user can read." Prevents data leakage on list endpoints.

Most applications need at least route-level + service-level. High-security applications add query-level.

### The Decorator/Guard Pattern (Framework Integration)

Regardless of your permission model, enforcement at the route level follows this shape:

```typescript
// 1. Decorator attaches metadata
const Roles = (...roles: string[]) => SetMetadata('roles', roles);

// 2. Guard reads metadata and checks
class RolesGuard implements CanActivate {
  canActivate(context: ExecutionContext): boolean {
    const required = this.reflector.get<string[]>('roles', context.getHandler());
    if (!required) return true;
    const user = context.switchToHttp().getRequest().user;
    return required.some(role => user.roles.includes(role));
  }
}

// 3. Applied to routes
@Roles('admin')
@UseGuards(RolesGuard)
handleRequest() { ... }
```

This pattern works with NestJS, can be adapted to Express middleware, Fastify hooks, or any framework with request interception.

### Role Storage and Resolution

Roles can be stored in:
- **JWT claims**: Fast (no DB lookup), but can't be revoked until token expires. Best for short-lived tokens.
- **Session**: Revocable, server-controlled. Requires session store.
- **Database**: Most flexible, queried per-request or cached. Needed for dynamic role assignment.

```typescript
// Common pattern: resolve roles early in the request pipeline
async function resolveUserRoles(userId: string): Promise<string[]> {
  // Option 1: From JWT (already available)
  // Option 2: From cache (fast, revocable)
  const cached = await cache.get(`roles:${userId}`);
  if (cached) return JSON.parse(cached);

  // Option 3: From database (authoritative)
  const roles = await db.userRoles.findMany({ where: { userId } });
  await cache.set(`roles:${userId}`, JSON.stringify(roles), 'EX', 300);
  return roles;
}
```

### Testing Authorization

```typescript
// Test the permission definition, not the framework integration
describe('abilities', () => {
  it('allows authors to update own articles', () => {
    const user = { id: '1', role: 'author' };
    const ability = defineAbilityFor(user);
    const ownArticle = { id: 'a1', authorId: '1' };
    const otherArticle = { id: 'a2', authorId: '2' };

    expect(ability.can('update', ownArticle)).toBe(true);
    expect(ability.can('update', otherArticle)).toBe(false);
  });

  it('prevents non-admins from deleting published articles', () => {
    const user = { id: '1', role: 'editor' };
    const ability = defineAbilityFor(user);
    expect(ability.can('delete', { published: true })).toBe(false);
  });
});
```

Test the rules, not the framework plumbing. Authorization tests should read like business requirements.

### Migration Strategy

When adding RBAC to an existing application:

1. **Start with a default-allow migration**: Add the permission system but don't enforce it. Log what WOULD be denied.
2. **Audit the logs**: Identify false positives (legitimate access that would be blocked).
3. **Switch to default-deny**: Enable enforcement once logs are clean.
4. **Add a superadmin escape hatch**: During migration, have a way to bypass permissions for debugging.

### Role Hierarchy Implementation

If your chosen approach doesn't include role hierarchy (most don't), implement it in the role-resolution layer:

```typescript
const ROLE_HIERARCHY: Record<string, string[]> = {
  admin: ['editor', 'viewer'],
  editor: ['viewer'],
  viewer: [],
};

function getEffectiveRoles(role: string): string[] {
  const inherited = ROLE_HIERARCHY[role] ?? [];
  return [role, ...inherited.flatMap(getEffectiveRoles)];
}

// getEffectiveRoles('admin') → ['admin', 'editor', 'viewer']
```

## Dependencies & Touchpoints

RBAC interacts with these parts of a typical codebase:

| Touchpoint | Interaction |
|-----------|-------------|
| **Authentication layer** | Provides the authenticated user identity and role claims. RBAC starts AFTER authentication. |
| **Database schema** | Roles table, user_roles junction, optionally permissions and role_permissions tables. |
| **API/route layer** | Enforcement via middleware, guards, or decorators. Route metadata declares required roles. |
| **Service/business logic** | Fine-grained checks for instance-level authorization (e.g., "is this user the resource owner?"). |
| **Database queries** | Query-level filtering to return only authorized records. Prevents data leakage on list endpoints. |
| **Frontend/UI** | Conditional rendering based on user permissions. Ability rules can be serialized and sent to the client. |
| **Audit logging** | Log authorization decisions (especially denials) for security auditing. |
| **Multi-tenancy** | If present, tenant isolation is often the first authorization check before role-based checks. |

When using this skill to plan an implementation, provide context about all of these touchpoints in your project.

## Anti-Patterns

1. **Hardcoded role checks scattered in code**: `if (user.role === 'admin')` throughout the codebase. Impossible to audit, fragile when roles change. Always use an abstraction layer.

2. **Checking permissions after loading data**: Loading all records then filtering by permission in application code. Leaks data if filtering has bugs, wastes resources. Push authorization into the query layer where possible.

3. **Conflating authentication and authorization**: "Is the user logged in?" and "can the user do this?" are separate concerns. Keep them in separate middleware/layers with a clean boundary.

4. **No resource-level context**: Checking "is user an admin?" without considering "admin of WHAT?" Breaks immediately in multi-tenant or resource-ownership scenarios.

5. **Permissions as unstructured strings**: `user.permissions.includes('edit_posts')` — no type safety, no resource model, typo-prone, no relationship between permissions. Use structured permission objects.

6. **Over-engineering for simple needs**: Using OpenFGA or a full policy engine when you have 3 roles and 5 permissions. Match the solution complexity to the problem complexity.

7. **Ignoring permission revocation**: Most implementations handle granting well but don't consider what happens when a role is removed. Cached permissions (JWTs, in-memory) may outlive the revocation. Design for revocation from the start.

## Research Trail

### Repositories Surveyed
20+ repositories and patterns surveyed across 6 search strategies covering function signatures (`hasPermission`, `checkAccess`, `canUser`), topic searches (authorization, rbac), framework-specific patterns (NestJS guards, Next.js middleware), and architectural patterns (bitwise flags, Zanzibar/ReBAC).

### Repositories Analyzed in Depth

| Repository | Why selected | Key files read |
|-----------|-------------|----------------|
| [stalniy/casl](https://github.com/stalniy/casl) | Best ability-based lib, isomorphic, DB query integration | `AbilityBuilder.ts`, `PureAbility.ts`, `RuleIndex.ts`, `Rule.ts`, `casl-prisma/README.md` |
| [casbin/node-casbin](https://github.com/casbin/node-casbin) | Most established configurable policy engine, unique metamodel | `coreEnforcer.ts`, `model.ts`, `defaultRoleManager.ts`, `defaultEffectorStream.ts`, `rbac_model.conf` |
| [onury/accesscontrol](https://github.com/onury/accesscontrol) | Unique attribute-filtering + own/any distinction | `AccessControl.ts`, `Permission.ts`, `Query.ts` |
| [OpenFGA](https://github.com/openfga/js-sdk) | Best Zanzibar/ReBAC implementation, CNCF-backed | JS SDK README, OpenFGA concepts docs, authorization concepts docs |
| [cerbos/cerbos](https://github.com/cerbos/cerbos) | Best external PDP, YAML policies, derived roles | SDK README, resource policies docs |
| [NestJS](https://github.com/nestjs/docs.nestjs.com) | Most representative framework integration pattern | `security/authorization.md`, `guards.md` |
| [gatehouse-ts](https://github.com/9Morello/gatehouse-ts) | Zero-dep multi-paradigm (RBAC+ABAC+ReBAC) | README |

### Recommended Further Reading

- [stalniy/casl](https://github.com/stalniy/casl) — Best-in-class ability-based authorization with database query integration. Start here for most web applications.
- [casbin/node-casbin](https://github.com/casbin/node-casbin) — Understand the PERM metamodel. The model-conf architecture is a genuinely different way to think about authorization.
- [OpenFGA docs](https://openfga.dev/docs) — If you need to understand ReBAC/Zanzibar. The modeling guides are excellent.
- [cerbos/cerbos](https://github.com/cerbos/cerbos) — Policy-as-code done well. Read the derived roles documentation for elegant dynamic role resolution.
- [onury/accesscontrol](https://github.com/onury/accesscontrol) — The own/any pattern and attribute filtering. Even if you use a different library, these concepts are worth understanding.
