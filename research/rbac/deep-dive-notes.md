# Deep Dive Notes: RBAC

## Repository Analysis

---

### stalniy/casl

**Repo:** https://github.com/stalniy/casl
**Files read:** `packages/casl-ability/src/AbilityBuilder.ts`, `packages/casl-ability/src/PureAbility.ts`, `packages/casl-ability/src/RuleIndex.ts`, `packages/casl-ability/src/Rule.ts`, `packages/casl-ability/README.md`, `packages/casl-prisma/README.md`, `packages/casl-mongoose/README.md`

**Approach in one sentence:** Ability-based authorization where rules are declarative {action, subject, conditions, fields} objects built via `can()/cannot()`, checked via `ability.can(action, subject)`, and translatable to database queries.

**Key abstractions:**
- **Ability**: Central object holding all rules. Created via `AbilityBuilder.build()`. Has `can(action, subject, field)` and `cannot()` methods.
- **Rule**: Individual permission rule with action, subject, conditions (MongoDB-style), fields, inverted flag, and priority.
- **RuleIndex**: Two-level Map (`subject → action → rules[]`) providing O(1) lookup. Supports wildcards ("manage"/"all").
- **AbilityBuilder**: Fluent builder with `can()` and `cannot()` that accumulates raw rules, then builds an Ability.
- **ForbiddenError**: Thrown via `ForbiddenError.from(ability).throwUnlessCan(action, subject)` for enforcement.
- **accessibleBy**: Translates ability rules into database query conditions (Prisma `where`, Mongoose query).

**Essential code pattern:**

```typescript
// DEFINING ABILITIES
import { AbilityBuilder, createMongoAbility } from '@casl/ability';

function defineAbilityFor(user) {
  const { can, cannot, build } = new AbilityBuilder(createMongoAbility);

  if (user.isAdmin) {
    can('manage', 'all'); // wildcard: all actions on all subjects
  } else {
    can('read', 'all');
    can('update', 'Article', ['title', 'description'], { authorId: user.id });
    cannot('delete', 'Article', { published: true });
  }
  return build();
}

// CHECKING PERMISSIONS
const ability = defineAbilityFor(user);
ability.can('read', 'Article');              // type-level check
ability.can('update', articleInstance, 'title'); // instance + field check

// ENFORCING AT DATABASE LEVEL (Prisma)
import { accessibleBy } from '@casl/prisma';
const posts = await prisma.post.findMany({
  where: accessibleBy(ability, 'read').Post
});
```

**What's non-obvious:** CASL's conditions use MongoDB-style operators (`$eq`, `$in`, `$lt`, etc.) which can be compiled into different database query languages. The same rule set works for both runtime checks AND database filtering — meaning you can check `ability.can('read', post)` on a single object AND generate a Prisma `where` clause from the same rules. This is the isomorphic property: rules defined once, enforced everywhere (client, API, database).

**Strongest at:** Isomorphic usage (same rules on client and server), database query integration, field-level permissions, conditions on object properties. The `accessibleBy` pattern is uniquely powerful — it pushes authorization into the query layer, avoiding N+1 permission checks.

**Weakest at:** No built-in role hierarchy — you implement it yourself in the `defineAbilityFor` function. Condition matching is limited to MongoDB-style operators (no arbitrary functions). The mental model requires understanding "rules are evaluated in order, last match wins for same action+subject."

---

### casbin/node-casbin

**Repo:** https://github.com/casbin/node-casbin
**Files read:** `src/coreEnforcer.ts`, `src/model/model.ts`, `src/rbac/defaultRoleManager.ts`, `src/effect/defaultEffectorStream.ts`, `examples/rbac_model.conf`

**Approach in one sentence:** Model-configuration-driven access control where the request shape, policy format, effect aggregation, and matching logic are defined in a separate model file (PERM: Policy, Effect, Request, Matchers), making the access control model swappable without code changes.

**Key abstractions:**
- **Model (PERM)**: Configuration defining four sections — Request definition (r = sub, obj, act), Policy definition (p = sub, obj, act), Effect (e = how to aggregate), Matchers (m = boolean expression).
- **Enforcer**: Core class. `enforce(sub, obj, act)` evaluates the request against all policies using the matcher expression.
- **RoleManager**: Stores and traverses role hierarchy as a graph. `hasLink(name1, name2)` does depth-limited recursive traversal.
- **Adapter**: Persistence abstraction for policies (file, database, API). Swappable.
- **Effector/EffectorStream**: Aggregates individual policy match results into final decision (allow-override, deny-override, allow-and-deny, priority-based).
- **Watcher**: Multi-node consistency — notifies other enforcers when policies change.

**Essential code pattern:**

```conf
# rbac_model.conf — THE MODEL IS THE ARCHITECTURE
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
// Usage
import { newEnforcer } from 'casbin';

const enforcer = await newEnforcer('rbac_model.conf', 'policy.csv');

// Add role hierarchy
await enforcer.addRoleForUser('alice', 'admin');

// Check permission
const allowed = await enforcer.enforce('alice', 'data1', 'read');

// Policy can come from DB via adapter
const enforcer = await newEnforcer('model.conf', new PostgresAdapter());
```

**What's non-obvious:** The model file IS the architecture. You can switch from ACL to RBAC to ABAC by changing the model file alone — no code changes. The matcher expression `g(r.sub, p.sub)` is what enables role hierarchy: `g()` is a function generated from the RoleManager that checks if request subject has a role matching the policy subject. The effect expression determines how multiple matching policies combine (allow-override vs deny-override). This is a genuine metamodel — the model describes how to interpret policies.

**Strongest at:** Model flexibility (switch ACL/RBAC/ABAC without code changes), multi-node consistency via watchers, mature adapter ecosystem (20+ database adapters), role hierarchy built-in. Good for systems where authorization model may evolve or where you need the same engine across multiple languages (Go, Java, Python, Node.js etc all share the same model file format).

**Weakest at:** Cognitive overhead of the PERM metamodel. The model configuration language is an extra layer to learn and debug. Performance is matcher-expression-evaluation-based rather than indexed lookup. No built-in field-level permissions or attribute filtering on returned data.

---

### onury/accesscontrol

**Repo:** https://github.com/onury/accesscontrol
**Files read:** `src/AccessControl.ts`, `src/core/Permission.ts`, `src/core/Query.ts`

**Approach in one sentence:** Grant-based RBAC with attribute filtering where permissions map `role → resource → action:possession → [attributes]`, distinguishing between "own" and "any" possession, and returning not just boolean but the list of allowed attributes for data filtering.

**Key abstractions:**
- **AccessControl**: Central class holding grants. `grant(role)` adds permissions, `can(role)` queries them.
- **Grant**: Internal structure `{ role: { resource: { "action:possession": [attributes] } } }` stored as in-memory object.
- **Possession**: Either "own" (only user's resources) or "any" (all resources). Every action has both variants.
- **Permission**: Result of a check. Has `.granted` (boolean) AND `.attributes` (string[] of allowed fields) AND `.filter(data)` method.
- **Query**: Chainable API for checking permissions: `ac.can('user').readOwn('article')`.
- **Access**: Chainable API for granting permissions: `ac.grant('admin').createAny('article', ['*'])`.

**Essential code pattern:**

```typescript
import { AccessControl } from 'accesscontrol';

const ac = new AccessControl();

// Define grants
ac.grant('user')
  .readOwn('profile', ['*'])          // all attributes of own profile
  .updateOwn('profile', ['*', '!role']) // all except role
  .readAny('article');                 // any article, all attributes

ac.grant('admin')
  .extend('user')                      // inherit user permissions
  .updateAny('profile')
  .deleteAny('article');

// Check permission — returns Permission with attributes
const permission = ac.can('user').readOwn('profile');
permission.granted;     // true
permission.attributes;  // ['*']

// Filter response data by allowed attributes
const filtered = permission.filter(userData);

// Own vs Any distinction
ac.can('user').deleteAny('article').granted;  // false
ac.can('admin').deleteAny('article').granted; // true
```

**What's non-obvious:** The own/any possession distinction solves a common RBAC pain point elegantly. Instead of conditions on every rule ("where author = currentUser"), the possession is baked into the action type. And the `.attributes` return + `.filter()` method means authorization isn't just boolean — it controls WHAT data the user sees, not just WHETHER they see it. Attribute filtering via glob patterns (`['*', '!password', '!creditCard']`) is practical for API response shaping.

**Strongest at:** API response filtering (return only authorized fields), the own/any distinction is immediately useful, simple mental model, role inheritance, in-memory performance (no async), good for CRUD-heavy applications where you need per-field authorization.

**Weakest at:** No conditions beyond own/any (can't express "articles created in last 24 hours"). No async conditions. No database query integration. The library is no longer actively maintained (last significant update was 2019). Lock mechanism is one-way with no unlock — "you swallow the key."

---

### OpenFGA (Zanzibar/ReBAC)

**Repo:** https://github.com/openfga/js-sdk
**Docs read:** https://openfga.dev/docs/concepts, https://openfga.dev/docs/authorization-concepts

**Approach in one sentence:** Relationship-based access control inspired by Google Zanzibar, where permissions are derived from relationship tuples `(user, relation, object)` stored in an external service, supporting complex permission inheritance through relationship graph traversal.

**Key abstractions:**
- **Authorization Model**: Type definitions with relations. Types are resources (document, folder, org), relations are permission/role names (viewer, editor, owner).
- **Relationship Tuple**: `{user, relation, object}` — e.g., `{user: "user:anne", relation: "editor", object: "document:roadmap"}`. This IS the permission data.
- **Relation Definition**: Can be `direct` (explicit tuple) or `computed` (derived from other relations). `editor` can include all `owner`s via `define editor: [user] or owner`.
- **Store**: Isolation boundary containing models and tuples. Data never crosses stores.
- **Check API**: "Does this relationship exist?" — traverses the graph to find direct or implied relationships.
- **ListObjects API**: "Which objects of type X can user Y access?" — bulk query.
- **Contextual Tuples**: Temporary tuples for request-scoped permissions (e.g., "user is on VPN right now").

**Essential code pattern:**

```typescript
// Authorization Model (DSL)
model
  schema 1.1

type user

type document
  relations
    define owner: [user]
    define editor: [user] or owner
    define viewer: [user] or editor

type folder
  relations
    define owner: [user]
    define viewer: [user] or owner
    define document_viewer: viewer  // propagates to contained docs

// Writing relationship tuples
await fgaClient.write({
  writes: [
    { user: "user:anne", relation: "editor", object: "document:roadmap" },
    { user: "user:bob", relation: "viewer", object: "folder:engineering" },
  ]
});

// Checking permissions
const { allowed } = await fgaClient.check({
  user: "user:anne",
  relation: "viewer",    // can anne view?
  object: "document:roadmap",
});
// true — because anne is editor, and editor implies viewer

// List all documents anne can view
const { objects } = await fgaClient.listObjects({
  user: "user:anne",
  relation: "viewer",
  type: "document",
});
```

**What's non-obvious:** ReBAC is a superset of RBAC. Any role-based system can be modeled as relationships (`user:alice` → `member` → `org:acme`; `org:acme#member` → `viewer` → `document:X`). But ReBAC also handles things RBAC can't: folder→document inheritance, org→team→member hierarchies, shared-with relationships. The model expresses that "editor implies viewer" declaratively — no code needed. Contextual tuples let you add request-scoped relationships (IP-based, time-based) without storing permanent state.

**Strongest at:** Complex hierarchical permissions (org → team → project → resource), document sharing models, systems where permissions are relationships (Google Drive, GitHub-like), very high scale (Google built Zanzibar for billions of checks/day). Centralized permission data means one source of truth across microservices.

**Weakest at:** Requires running a separate service (OpenFGA server). Every permission check is a network call. No field-level authorization. Overkill for simple role-based systems. The relationship model requires careful design — it's a new data modeling skill to learn. Eventual consistency between tuple writes and reads.

---

### cerbos/cerbos

**Repo:** https://github.com/cerbos/cerbos, https://github.com/cerbos/cerbos-sdk-javascript
**Docs read:** Cerbos resource policies documentation

**Approach in one sentence:** External Policy Decision Point (PDP) where authorization policies are written in YAML (declarative, Git-versioned), the PDP runs as a sidecar/service, and applications ask "is this allowed?" via API calls with full request context.

**Key abstractions:**
- **PDP (Policy Decision Point)**: Stateless service that evaluates policies. Deployed as sidecar, service, or Lambda.
- **Resource Policy**: YAML file defining rules per resource type. Rules map roles to allowed actions with optional conditions.
- **Derived Roles**: Dynamic roles computed from request context (e.g., "owner" when `request.resource.attr.owner == request.principal.id`).
- **Principal**: The actor — has id, roles, and attributes.
- **CheckResources API**: "Can this principal do this action on this resource?" — returns allow/deny per action.
- **PlanResources API**: "Which resources of type X can this principal access?" — returns query plan.

**Essential code pattern:**

```yaml
# policies/document.yaml — POLICY AS CODE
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
// Application code — SDK call
import { GRPC } from "@cerbos/grpc";

const cerbos = new GRPC("localhost:3593");

const allowed = await cerbos.isAllowed({
  principal: { id: "user1", roles: ["user"], attr: { department: "eng" } },
  resource: { kind: "document", id: "doc1", attr: { owner: "user1", status: "draft" } },
  action: "update",
});
```

**What's non-obvious:** Cerbos's `PlanResources` API is underappreciated — it returns a query plan (AST of conditions) that can be translated into a database WHERE clause, similar to CASL's `accessibleBy` but from an external service. Derived roles solve the "owner" problem elegantly: instead of hard-coding role resolution, you define it as a policy rule. Policies are versioned and can be A/B tested. Deny rules take precedence over allow rules, which is a safe default.

**Strongest at:** Policy-as-code (Git-versioned, PR-reviewed, tested). Clean separation between policy authoring and enforcement. Works across any language/framework (the PDP is language-agnostic). Derived roles handle common dynamic-role patterns. Audit trail built-in.

**Weakest at:** Network overhead for every permission check (mitigated by sidecar deployment). Requires operating an additional service. YAML policy language has its own learning curve. No field-level attribute filtering. Condition expressions use CEL (Common Expression Language) which is another thing to learn.

---

### NestJS Guards Pattern (Framework Integration)

**Repo:** https://github.com/nestjs/docs.nestjs.com (documentation)
**Files read:** `content/security/authorization.md`, `content/guards.md` (via Context7)

**Approach in one sentence:** Framework-level enforcement using decorators to annotate routes with required roles/permissions and guards (implementing CanActivate) to intercept requests and check those requirements against the authenticated user.

**Key abstractions:**
- **Guard**: Class implementing `CanActivate` interface. Returns boolean from `canActivate(context: ExecutionContext)`.
- **Decorator**: Custom metadata decorator (e.g., `@Roles('admin')`) using `SetMetadata()` to attach required roles to route handlers.
- **Reflector**: Service that reads metadata from route handlers and classes. Guards use it to discover required roles.
- **ExecutionContext**: Provides access to the request, handler, and class — the guard's view of the world.

**Essential code pattern:**

```typescript
// 1. Define the decorator
import { SetMetadata } from '@nestjs/common';
export const ROLES_KEY = 'roles';
export const Roles = (...roles: string[]) => SetMetadata(ROLES_KEY, roles);

// 2. Implement the guard
@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>(ROLES_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);
    if (!requiredRoles) return true; // no roles required = public
    const { user } = context.switchToHttp().getRequest();
    return requiredRoles.some((role) => user.roles?.includes(role));
  }
}

// 3. Use on routes
@Roles('admin')
@UseGuards(RolesGuard)
@Get('admin/dashboard')
getAdminDashboard() { ... }
```

**What's non-obvious:** This pattern is about the ENFORCEMENT POINT, not the permission model. The guard can wrap ANY of the other approaches (CASL abilities, Casbin enforcer, external PDP call). The `getAllAndOverride` method checks handler-level metadata first, then class-level — enabling per-route overrides of class-level defaults. Guards compose with the DI system, so they can inject any service (database, cache, external auth service).

**Strongest at:** Clean separation of authorization from business logic. Declarative — you see permissions on the route definition. Composable — multiple guards can chain. Framework-integrated — works with DI, middleware pipeline, exception filters.

**Weakest at:** This is an enforcement pattern, not a permission model. You still need something (CASL, Casbin, custom logic, external service) to actually evaluate permissions. Simple role-includes-check is insufficient for most real applications. Doesn't handle resource-level or field-level authorization by itself.

---

### Bitwise Permission Flags

**Source:** Multiple gists, blog posts, and small libraries

**Approach in one sentence:** Permissions encoded as powers of 2 in a single integer, checked via bitwise AND, combined via bitwise OR — the fastest possible permission check, fitting all permissions in one database column.

**Key abstractions:**
- **Permission Enum**: Each permission is a power of 2 (`1 << 0`, `1 << 1`, etc.)
- **User Permission Value**: Single integer combining all granted permissions via OR.
- **Check**: `(userPerms & requiredPerm) === requiredPerm` — constant time.
- **Combine**: `userPerms | newPerm` — add permission. `userPerms & ~perm` — remove.

**Essential code pattern:**

```typescript
// Define permissions as bit flags
enum Permission {
  READ       = 1 << 0,  // 1
  WRITE      = 1 << 1,  // 2
  DELETE     = 1 << 2,  // 4
  ADMIN      = 1 << 3,  // 8
  MANAGE_USERS = 1 << 4, // 16
}

// Combine into role presets
const ROLES = {
  viewer: Permission.READ,
  editor: Permission.READ | Permission.WRITE,
  admin:  Permission.READ | Permission.WRITE | Permission.DELETE | Permission.ADMIN,
};

// Check permission — single bitwise operation
function hasPermission(userPerms: number, required: Permission): boolean {
  return (userPerms & required) === required;
}

// Check multiple permissions (all required)
function hasAllPermissions(userPerms: number, ...required: Permission[]): boolean {
  const mask = required.reduce((m, p) => m | p, 0);
  return (userPerms & mask) === mask;
}

// Store in database as single integer column
// user.permissions = Permission.READ | Permission.WRITE; // = 3
```

**What's non-obvious:** Discord uses this pattern for their permission system — they have ~40 permissions stored as a single bigint. The BigInt variant supports 64+ permissions. The pattern composes well with role hierarchies: a role's permissions are pre-computed as a single integer, and checking is O(1). This is dramatically faster than any rule-matching or policy-evaluation approach. The weakness is expressiveness: you can only express "has permission X", not "has permission X on resource Y where condition Z."

**Strongest at:** Raw performance (O(1) check), minimal storage (one integer column), extreme simplicity, easy to understand and debug. Works perfectly for global permissions that don't vary by resource instance.

**Weakest at:** No resource-level or instance-level authorization. No conditions or attributes. Limited to ~32 permissions with regular int, ~64 with bigint. Adding/removing permissions requires careful bit management. No field-level filtering.

---

## Cross-Repository Synthesis

### Universal Patterns (present in ALL good implementations)

1. **Subject-Action-Resource triple**: Every approach models permissions as some variant of "can [subject] perform [action] on [resource]?" — whether it's `ability.can(action, subject)`, `enforcer.enforce(sub, obj, act)`, `ac.can(role).readAny(resource)`, or `fgaClient.check({user, relation, object})`.

2. **Separation of definition from enforcement**: Rules/policies/grants are defined in one place and checked in another. No good implementation mixes "what permissions exist" with "how to enforce them."

3. **Default deny**: All implementations default to denying access when no matching rule is found. Explicit grants are required.

4. **Role-to-permission indirection**: Even the simplest implementations have a layer of indirection between "who the user is" and "what they can do." Direct user→permission mapping is universally avoided in favor of user→role→permission.

5. **Composability**: Good implementations let you combine multiple rules/policies. Deny overrides allow in most systems.

### Key Decision Points (where implementations diverge)

1. **Embedded vs. External**: Is the authorization engine in your application process (CASL, AccessControl, Casbin) or a separate service (OpenFGA, Cerbos, OPA)?
   - Embedded = no network overhead, simpler deployment, but coupled to your language
   - External = language-agnostic, centralized policy management, but adds infrastructure

2. **Code-defined vs. Data-defined permissions**: Are permissions defined in application code (CASL rules, AccessControl grants) or in configuration/data (Casbin model files, Cerbos YAML, OpenFGA tuples)?
   - Code-defined = type-safe, easy to test, changes require deployment
   - Data-defined = runtime changes, non-developer-editable, but harder to type-check

3. **Boolean vs. Attribute-filtering**: Does the check return just allow/deny (most approaches) or also what attributes/fields are accessible (AccessControl, CASL with fields)?
   - Boolean = simpler mental model
   - Attribute-filtering = controls what data users see, not just whether they see it

4. **Instance-level vs. Type-level**: Can permissions depend on the specific resource instance (CASL conditions, Cerbos derived roles, OpenFGA relationship) or only on the resource type (basic RBAC, bitwise flags)?
   - Instance-level = "user can edit their OWN posts" (most real apps need this)
   - Type-level = "admins can edit posts" (simpler but less expressive)

5. **Query integration**: Can the authorization system generate database queries (CASL accessibleBy, Cerbos PlanResources) or must you check each record individually?
   - Query integration = efficient for listing pages, avoids N+1 permission checks
   - Per-record = simpler to implement but scales poorly for list views

### Anti-Patterns (observed in discarded implementations)

1. **Hardcoded role checks**: `if (user.role === 'admin')` scattered throughout code. No abstraction, impossible to audit, fragile.

2. **No resource-level context**: Systems that only check "is user an admin?" without considering "an admin of WHAT?" Break down immediately in multi-tenant or resource-ownership scenarios.

3. **Permissions-as-strings with no structure**: `user.permissions.includes('edit_posts')` — no type safety, no resource model, typo-prone, no relationship between permissions.

4. **Mixing authentication and authorization**: Conflating "who is this user?" (authentication) with "what can they do?" (authorization). These should be separate concerns with a clean boundary.

5. **Checking permissions after data access**: Loading all data first, then filtering by permissions. Wasteful and potentially leaks data if filtering has bugs.

6. **Over-engineering for simple needs**: Using OpenFGA or a policy engine when you have 3 roles and 5 permissions. The complexity tax of external services isn't justified for simple systems.
