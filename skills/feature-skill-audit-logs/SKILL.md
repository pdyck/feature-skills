---
name: audit-logs
description: "Use this skill when implementing audit logging, activity tracking, or change history in an application. Triggers include: adding audit trails, tracking user actions, recording data changes, building activity feeds, implementing compliance logging (SOC 2, GDPR accountability), creating admin dashboards with 'who changed what', before/after diffs, or any system that needs to answer 'what happened and who did it.' Covers capture strategies, storage patterns, multi-tenant isolation, retention, querying, and SIEM integration."
---

# Audit Logs

## Intent

Record a tamper-resistant trail of **who** did **what** to **which resource**, **when**, and **why** — enabling compliance auditing, debugging, accountability, and customer-facing activity feeds. This skill covers the full lifecycle: event capture, storage, querying, retention, and external streaming.

## Scope

- **Language focus:** Researched across TypeScript/JavaScript primarily, with Go implementations for event-sourcing patterns. Patterns are transferable.
- **Stack-specific:** No — code patterns are from reference repos, not a target framework.
- **Adaptation required:** Storage layer (SQL schema, ORM integration), queue system (BullMQ, SQS, etc.), search backend (Elasticsearch, native DB), and framework-level middleware/decorators must be adapted to the target stack.

## Core Concepts

Every audit log system, regardless of approach, is built on five concepts:

### 1. Audit Event
The atomic unit — an immutable record of something that happened. Universal shape:

| Field | Purpose | Examples |
|-------|---------|---------|
| **actor** | Who performed the action | `{ type: "user", id: "u_123", email: "..." }` |
| **action** | What was done | `"secret.created"`, `"user.login"`, `"role.updated"` |
| **target** | What was acted upon | `{ type: "secret", id: "s_456", name: "DB_PASSWORD" }` |
| **context** | Where/how it happened | `{ ipAddress, userAgent, requestId, source: "api" }` |
| **metadata** | Action-specific details | `{ environment: "prod", secretPath: "/app/db" }` |
| **timestamp** | When it happened | ISO-8601, server-generated |
| **orgId / tenantId** | Multi-tenant scope | Required for SaaS |

Key design decisions:
- **Fixed core + flexible metadata**: Core fields (actor, action, target, timestamp) are indexed and queryable. Variable data goes in a JSONB/JSON `metadata` field.
- **Hierarchical action naming**: Use dot-separated names (`resource.verb` or `resource.subresource.verb`) for filtering and grouping. Example: `secret.created`, `secret.version.rolled_back`.
- **Actor types**: Support multiple actor types — human users, service accounts, API keys, system/platform actors. Use a discriminated union: `{ type: "user" | "identity" | "service" | "platform", metadata: {...} }`.

### 2. Capture Layer
The mechanism that creates audit events. Three fundamental strategies exist (see Approaches).

### 3. Write Pipeline
How events get from capture to storage. Ranges from synchronous in-transaction writes to async queue-based pipelines. The choice determines consistency guarantees and performance impact.

### 4. Storage & Query Layer
Where audit events live and how they're retrieved. Ranges from a single table with SQL queries to dual-storage (relational DB for writes + search engine for reads).

### 5. Lifecycle Management
Retention policies, archival, streaming to external systems (SIEM), and deletion ceremonies. Critical for compliance and SaaS pricing tiers.

## Approaches

### Approach A: Explicit Service Calls (Manual Instrumentation)

**Best when:** You need rich, context-specific metadata per event type; your event vocabulary is well-defined; you want full control over what's logged.

**Tradeoffs:** Maximum metadata richness and type safety. Every new endpoint requires explicit audit calls — risk of silent gaps if a developer forgets. Maintenance scales linearly with API surface (~300+ event types in a mature SaaS).

**Reference pattern** (from Infisical/infisical):

The Fastify plugin extracts actor context from auth, then every route handler manually creates typed audit events:

```typescript
// Fastify plugin: auto-extract actor context from auth on every request
// From: backend/src/server/plugins/audit-log.ts
fastify.addHook('onRequest', async (req) => {
  req.auditLogInfo = {
    actor: resolveActorFromAuth(req.auth),
    ipAddress: req.ip,
    userAgent: req.headers['user-agent'],
    userAgentType: detectAgentType(req.headers),
  };
});

// Route handler: explicit audit call with typed event
// From: backend/src/server/routes/v3/deprecated-secret-router.ts
await server.services.auditLog.createAuditLog({
  projectId,
  ...req.auditLogInfo,
  event: {
    type: EventType.CREATE_SECRET,      // from ~300+ member enum
    metadata: {
      environment: req.body.environment,  // typed per event type
      secretPath: req.body.secretPath,
      secretId: secret.id,
      secretKey: req.params.secretName,
      secretVersion: secret.version,
    },
  },
});
```

The queue worker computes retention TTL from the org's license plan and writes asynchronously:

```typescript
// Queue worker: license-gated retention + async persistence
// From: backend/src/ee/services/audit-log/audit-log-queue.ts
queueService.start(QueueName.AuditLog, async (job) => {
  const { actor, event, ipAddress, projectId, userAgent, userAgentType } = job.data;
  let { orgId } = job.data;

  if (!orgId) {
    const project = await projectDAL.findById(projectId as string);
    orgId = project.orgId;
  }

  const plan = await licenseService.getPlan(orgId);
  if (plan.auditLogsRetentionDays === 0) return; // free tier: no audit logs

  const ttlInDays = Math.min(
    project?.auditLogsRetentionDays ?? Infinity,
    plan.auditLogsRetentionDays,
  );

  const auditLog = await auditLogDAL.create({
    actor: actor.type,
    actorMetadata: actor.metadata,
    ipAddress, orgId, projectId,
    eventType: event.type,
    expiresAt: new Date(Date.now() + ttlInDays * 86_400_000),
    eventMetadata: event.metadata,
    userAgentType,
  });

  await auditLogStreamService.streamLog(orgId, auditLog);
});
```

**DX pattern**: Define event types as a discriminated union so the compiler enforces metadata shape per event type. Infisical has ~300+ event types each with a typed metadata interface.

### Approach B: ORM / Middleware Interception (Automatic Capture)

**Best when:** You want baseline audit coverage without manual instrumentation; your audit needs focus on data changes (CRUD); the ORM mediates all writes.

**Tradeoffs:** Near-zero manual effort — every ORM-mediated write is captured. But limited to ORM operations (misses raw SQL, background jobs calling DB directly), and adding custom metadata requires extra plumbing. User context injection (who made the change) requires AsyncLocalStorage or similar.

**Reference pattern** (from kibae/typeorm-auditing):

A decorator clones entity metadata into a parallel audit table, and a subscriber copies snapshots on every write:

```typescript
// Subscriber: captures every insert/update/delete automatically
// From: kibae/typeorm-auditing/src/auditing-subscriber.ts
@EventSubscriber()
export class AuditingSubscriber implements EntitySubscriberInterface {
  private static subscribers: Array<{ origin: Function; target: Function }> = [];

  static Subscribe(origin: Function, target: Function) {
    AuditingSubscriber.subscribers.push({ origin, target });
  }

  private async saveHistory(
    entityType: Function | string,
    manager: EntityManager,
    entity: any,
    action: AuditingAction,
  ): Promise<void> {
    const target = AuditingSubscriber.subscribers.find(
      (item) => item.origin === entityType,
    )?.target;
    if (!target) return;

    const replica = new (target as any)();
    Object.assign(replica, { ...entity, _action: action });
    await manager.save(target, replica);
  }

  async afterInsert(event: InsertEvent<any>) {
    return this.saveHistory(event.metadata.target, event.manager,
      event.entity, AuditingAction.Create);
  }
  async afterUpdate(event: UpdateEvent<any>) {
    return this.saveHistory(event.metadata.target, event.manager,
      event.entity, AuditingAction.Update);
  }
  async afterRemove(event: RemoveEvent<any>) {
    return this.saveHistory(event.metadata.target, event.manager,
      event.databaseEntity, AuditingAction.Delete);
  }
}
```

For the embedded dual-table variant (from directus/directus), activity + revision records are created inside the mutation transaction:

```typescript
// Inline in ItemsService mutation methods — transactionally consistent
// From: directus/directus/api/src/services/items.ts
if (this.accountability && this.schema.collections[collection].accountability !== null) {
  const activity = await activityService.createOne({
    action: Action.CREATE,
    user: this.accountability.user,
    collection: this.collection,
    ip: this.accountability.ip,
    user_agent: this.accountability.userAgent,
    item: primaryKey,
  });

  if (this.schema.collections[collection].accountability === 'all') {
    const revisionDelta = await payloadService.prepareDelta(payload);
    await revisionsService.createOne({
      activity,
      collection: this.collection,
      item: primaryKey,
      data: revisionDelta,   // full snapshot for revert
      delta: revisionDelta,  // changed fields for display
    });
  }
}
```

**User context injection pattern**: Use AsyncLocalStorage to bind the current user to the async execution context, making it available in ORM subscribers without passing it through every call:

```typescript
// From BemiHQ/bemi-prisma — AsyncLocalStorage for request-scoped context
import { AsyncLocalStorage } from 'node:async_hooks';

const contextStore = new AsyncLocalStorage<Record<string, any>>();

// Express middleware sets context per-request
export const auditMiddleware = (req, res, next) => {
  contextStore.run({ userId: req.user.id, endpoint: req.path, ip: req.ip }, next);
};

// ORM subscriber reads context
const currentContext = () => contextStore.getStore() ?? {};
```

### Approach C: Database-Level CDC (Change Data Capture)

**Best when:** You need 100% capture reliability including raw SQL, migrations, and trigger-induced changes; you're on PostgreSQL; you want zero schema changes in the source database.

**Tradeoffs:** Captures everything (nothing can bypass WAL), but requires significant infrastructure (Debezium/CDC worker, message queue, stitching engine). Context injection (who made the change) requires creative bridging from app to DB layer. Eventually consistent — seconds of delay between change and audit record.

**Reference pattern** (from BemiHQ/bemi-prisma):

The app injects context as a SQL comment. A PostgreSQL trigger extracts it and emits into the WAL. A CDC worker stitches context with the actual row change.

```typescript
// APP SIDE: ORM extension appends context as SQL comment to write queries
// From: BemiHQ/bemi-prisma/src/index.ts
const prisma = originalPrisma.$extends({
  query: {
    async $allOperations({ args, query, operation }) {
      if (!WRITE_OPERATIONS.includes(operation)) return query(args);
      const context = currentBemiContext(); // from AsyncLocalStorage
      if (!context) return query(args);

      const contextComment = `/*Bemi ${JSON.stringify(context)} Bemi*/`;
      const [, result] = await prisma.$transaction([
        prisma.$executeRawUnsafe(contextComment),
        query(args),
      ]);
      return result;
    },
  },
});
```

```sql
-- DB SIDE: PostgreSQL trigger extracts context and emits to WAL
-- From: BemiHQ/bemi-prisma/src/cli.ts
CREATE OR REPLACE FUNCTION _bemi_row_trigger_func() RETURNS TRIGGER AS $$
DECLARE _bemi_metadata TEXT;
BEGIN
  SELECT split_part(split_part(current_query(), '/*Bemi ', 2), ' Bemi*/', 1)
    INTO _bemi_metadata;
  IF _bemi_metadata <> '' THEN
    PERFORM pg_logical_emit_message(true, '_bemi', _bemi_metadata);
  END IF;
  IF (TG_OP = 'DELETE') THEN RETURN OLD; ELSE RETURN NEW; END IF;
END; $$ LANGUAGE plpgsql;
```

The CDC worker stores changes in a separate database with full before/after JSON and the app context:

```typescript
// Change entity: the destination audit record
// From: BemiHQ/bemi-io/core/src/entities/Change.ts
{
  primary_key: string,       // PK of changed row
  before: JSONB,             // full row state before change
  after: JSONB,              // full row state after change
  context: JSONB,            // app context (userId, endpoint, etc.)
  database: string,
  schema: string,
  table: string,
  operation: 'CREATE' | 'UPDATE' | 'DELETE',
  committed_at: timestamp,
  transaction_id: bigint,
}
// GIN indexes on context, before, after for JSONB querying
```

### Approach D: Event Sourcing as Audit

**Best when:** Your entire system is built on event sourcing; the audit trail IS the system of record; you need provably complete, immutable history; you're building a new system from scratch.

**Tradeoffs:** Audit completeness by construction — it's impossible for state to change without an event. But requires building the entire system around event sourcing. Read performance requires projection infrastructure. Event schema evolution is a long-term concern.

**Reference pattern** (from zitadel/zitadel):

Every state change is an immutable event appended to a single table. Current state is derived by replaying events through reducers (projections).

```go
// The multi-tenant domain boundary
// From: zitadel/zitadel/internal/eventstore/aggregate.go
type Aggregate struct {
    ID            string        // resource ID
    Type          AggregateType // "user", "project", "org"
    ResourceOwner string        // org scope
    InstanceID    string        // tenant scope
    Version       Version
}

// Stored immutable fact
// From: zitadel/zitadel/internal/eventstore/event.go
type Event interface {
    Aggregate() *Aggregate
    Creator() string            // who (user ID)
    Type() EventType            // "user.human.added"
    Sequence() uint64           // per-aggregate ordering
    CreatedAt() time.Time
    Position() decimal.Decimal  // global cross-aggregate ordering
    Unmarshal(ptr any) error
}

// Concrete domain event — typed payload
// From: zitadel/zitadel/internal/repository/user/human.go
type HumanAddedEvent struct {
    eventstore.BaseEvent `json:"-"`
    UserName             string              `json:"userName"`
    FirstName            string              `json:"firstName,omitempty"`
    LastName             string              `json:"lastName,omitempty"`
    EmailAddress         domain.EmailAddress `json:"email,omitempty"`
}

const HumanAddedType = "user.human.added"
```

The audit API queries the same event table that drives application state:

```go
// Querying events (= audit log) with fluent builder
// From: zitadel/zitadel/internal/eventstore/search_query.go
events, err := eventstore.Filter(ctx,
    eventstore.NewSearchQueryBuilder(eventstore.ColumnsEvent).
        ResourceOwner(orgID).
        AddQuery().
        AggregateTypes("user").
        EventTypes("user.human.added", "user.locked", "user.removed").
        CreationDateAfter(since).
        Builder(),
)
```

## Decision Framework

Use these narrowing questions to choose your approach:

### Q1: Do you need field-level change tracking (before/after diffs)?

- **Yes → Approach B (ORM interception) or C (CDC)**. Explicit service calls (A) can include metadata but typically don't capture before-state automatically.
- **No, action-level is enough → Approach A (Explicit) or B (ORM)**. Simpler and lower storage cost.

### Q2: How critical is capture completeness?

- **Must capture everything (raw SQL, migrations, direct DB access) → Approach C (CDC)**. Only WAL-based capture is 100% reliable.
- **Capturing ORM-mediated changes is sufficient → Approach B (ORM interception)**. Simpler infrastructure.
- **We control all write paths and can instrument them → Approach A (Explicit)**. Maximum metadata richness.

### Q3: Are you building a new system from scratch?

- **Yes, and willing to adopt event sourcing → Consider Approach D**. Audit comes free, but it's an all-in architectural commitment.
- **No, adding audit to existing app → Approach A, B, or C**.

### Q4: What's your infrastructure appetite?

- **Minimal (single database, no message queue) → Approach B** with synchronous in-transaction writes.
- **Moderate (add a job queue like BullMQ) → Approach A** with async writes.
- **Full (Debezium, CDC, separate audit DB) → Approach C**.

### Q5: Is this a multi-tenant SaaS with tiered pricing?

- **Yes → Approach A is common** (Infisical pattern: license-gated retention, tiered storage, SIEM streaming as enterprise feature).
- **No → Any approach works**, choose based on Q1-Q4.

### Shortcut Recommendations

| Scenario | Recommendation |
|----------|---------------|
| **MVP / early-stage SaaS** | Approach B (ORM auto-capture) + single audit table. Add explicit calls for auth events. |
| **Growth-stage multi-tenant SaaS** | Approach A (explicit calls) + async queue + JSONB metadata. Add retention policies. |
| **Enterprise compliance-critical** | Approach A + C hybrid: explicit calls for rich metadata, CDC as catch-all safety net. |
| **New system, event-driven architecture** | Approach D (event sourcing). Audit is inherent. |
| **Adding audit to existing large codebase** | Approach B (ORM interception) for baseline + Approach A for high-value events. |

## Universal Implementation Notes

### Event Schema Design

Use a single table with JSONB metadata rather than separate tables per event type:

```sql
CREATE TABLE audit_logs (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL,              -- tenant scope
  project_id  UUID,                       -- optional sub-scope
  actor_type  VARCHAR(50) NOT NULL,       -- 'user', 'service', 'system'
  actor_id    VARCHAR(255),
  actor_metadata JSONB DEFAULT '{}',      -- email, name, etc.
  action      VARCHAR(255) NOT NULL,      -- 'secret.created'
  target_type VARCHAR(100),
  target_id   VARCHAR(255),
  target_name VARCHAR(255),
  event_metadata JSONB DEFAULT '{}',      -- action-specific data
  ip_address  INET,
  user_agent  TEXT,
  expires_at  TIMESTAMPTZ,               -- for retention policies
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),

  -- Indexes
  CONSTRAINT idx_audit_org_created ON audit_logs (org_id, created_at DESC),
  CONSTRAINT idx_audit_action ON audit_logs (action),
  CONSTRAINT idx_audit_actor ON audit_logs (actor_id),
  CONSTRAINT idx_audit_target ON audit_logs (target_type, target_id),
  CONSTRAINT idx_audit_metadata ON audit_logs USING GIN (event_metadata),
  CONSTRAINT idx_audit_expires ON audit_logs (expires_at) WHERE expires_at IS NOT NULL
);
```

Design principles observed across repos:
- **Denormalize actor/target names** alongside IDs — the audit log must be readable even if the referenced entity is deleted.
- **JSONB GIN index** on metadata enables queries like `event_metadata @> '{"environment": "production"}'` without predefined columns.
- **Partition by org_id + time** for large-scale SaaS. Monthly partitions enable fast retention via partition drops.

### Async Write Pipeline

The production pattern (Infisical, Retraced) uses a durable job queue:

```
HTTP Request → [extract actor context] → Route Handler
                                              ↓
                                    createAuditLog(event)
                                              ↓
                                    [enqueue to job queue]
                                              ↓
                                    Queue Worker:
                                    1. Resolve org from project
                                    2. Compute retention TTL from license
                                    3. INSERT into audit_logs
                                    4. Stream to external SIEM providers
                                    5. (Optional) dual-write to search index
```

Benefits: Write latency not added to request path. Queue provides retry semantics. Worker can enrich events (GeoIP, resolve names). Natural place for SIEM fan-out.

### Integrity Verification

For compliance-critical systems, add tamper evidence (from Retraced):

```typescript
// Canonical hash: deterministic SHA-256 of event fields
// From: retracedhq/retraced/retraced-js/src/event.ts
function buildHashTarget(event: Event, id: string): string {
  let canonical = "";
  canonical += `${encode(id)}:`;
  canonical += `${encode(event.action)}:`;
  canonical += event.target ? `${encode(event.target.id)}:` : ":";
  canonical += event.actor ? `${encode(event.actor.id)}:` : ":";
  canonical += event.group ? `${encode(event.group.id)}:` : ":";
  canonical += event.source_ip ? `${encode(event.source_ip)}:` : ":";
  canonical += event.is_failure ? "1:" : "0:";
  canonical += event.is_anonymous ? "1:" : "0:";
  if (event.fields) {
    for (const key of Object.keys(event.fields).sort()) {
      canonical += `${encode(key)}=${encode(event.fields[key])};`;
    }
  }
  return canonical;
}

const hash = crypto.createHash("sha256").update(canonical).digest("hex");
// Return hash to caller as receipt — they can independently verify
```

For stronger guarantees, chain hashes (each event's hash includes the previous event's hash) to detect deletions — not just modifications.

### Retention as a Feature

Retention is both a compliance requirement and a SaaS monetization lever:

```typescript
// Tiered retention pattern (from Infisical)
const retentionDays = Math.min(
  plan.auditLogsRetentionDays,          // license cap (e.g., 30 days)
  project.auditLogsRetentionDays ?? Infinity, // project override (shorter only)
);

const expiresAt = retentionDays > 0
  ? new Date(Date.now() + retentionDays * 86_400_000)
  : null; // null = retain indefinitely
```

Pruning strategies:
- **Application-level batch delete**: `DELETE FROM audit_logs WHERE expires_at < now() LIMIT 10000` in a cron job. Simple but creates write pressure.
- **Table partitioning**: Partition by month, `DROP PARTITION` for expired months. Zero-cost deletion, best for large scale.
- **Database TTL**: Some databases (e.g., ClickHouse) support native TTL per row.

### Customer-Facing Audit Log Viewer

The Retraced pattern: issue a short-lived, scoped viewer token that restricts the customer to their own org's events:

```typescript
// ViewerDescriptor: scoped, short-lived token for embeddable viewer
// Inspired by retracedhq/retraced/src/handlers/createViewerDescriptor.ts
const viewerToken = await createViewerToken({
  projectId,
  environmentId,
  groupId: customer.orgId,     // restrict to this customer
  actorId: customer.userId,    // who's viewing
  targetId: optionalResourceId, // further restrict to one resource
  ttl: 3600,                    // 1 hour
});

// Embed in customer's dashboard
// <AuditLogViewer token={viewerToken} />
```

### Testing Strategy

1. **Unit test the event creation**: Verify that each auditable action produces the correct event type and metadata shape.
2. **Integration test the pipeline**: Create an event → verify it lands in storage with correct fields, tenant scoping, and retention.
3. **Test capture completeness**: For automatic capture approaches, verify that every mutation type produces an audit record. For explicit approaches, maintain a checklist of audited routes.
4. **Test retention**: Verify expired events are pruned, and non-expired events survive pruning.
5. **Test tenant isolation**: Verify that querying as tenant A never returns tenant B's events.

## Dependencies & Touchpoints

| Touchpoint | Interaction |
|-----------|-------------|
| **Authentication/Authorization** | Source of actor identity (user ID, role, auth method). Auth middleware populates `req.auditLogInfo`. |
| **HTTP Framework** | Middleware/plugin extracts IP, user-agent, request metadata. Interceptors or decorators attach to routes. |
| **ORM / Database** | ORM plugins intercept writes. Audit table lives in same or separate database. CDC reads WAL. |
| **Job Queue** | Async audit writes go through BullMQ, SQS, NSQ, or similar. Provides retry semantics. |
| **Search Engine** | Optional dual-write to Elasticsearch/OpenSearch for full-text search on audit events. |
| **SIEM / Log Aggregation** | Enterprise feature: stream audit events to Datadog, Splunk, Azure Monitor, etc. |
| **Licensing / Billing** | Retention policies and feature access (audit log viewer, SIEM streaming) often gated by plan tier. |
| **Multi-tenant context** | Org/project/tenant ID must propagate through the entire capture → storage → query chain. |
| **Frontend** | Admin dashboard for viewing/filtering/exporting audit logs. Customer-facing embeddable viewer for their own events. |

## Anti-Patterns

### 1. Silent Audit Gaps
**Problem:** Purely manual audit calls (Approach A) with no automatic fallback. New endpoints get shipped without `createAuditLog` calls. Observed in Infisical — ~300+ event types means ~300+ places to remember.
**Fix:** Combine automatic baseline capture (ORM hooks for data changes) with explicit calls for non-CRUD events (login, permission changes, exports). Lint rule or test that checks every route handler has an audit call.

### 2. Full Snapshots Without Retention
**Problem:** Storing the entire entity state on every change, with no cleanup policy. Observed in typeorm-auditing — copies every column of every entity on every write.
**Fix:** Store deltas (changed fields only) for frequent-write entities. Implement retention policies from day one. Use table partitioning for cheap partition drops.

### 3. Synchronous Writes in Hot Paths
**Problem:** 2-3 extra synchronous INSERT operations per mutation, inside the same database transaction. Observed in Directus — doubles write latency for tracked collections.
**Fix:** Move audit writes to an async queue for performance-sensitive paths. Keep synchronous only when you need the audit record for immediate use (e.g., undo/revert).

### 4. Mutable Audit Service Singletons
**Problem:** Storing per-request state (action, userId callback) on a singleton service, causing race conditions under concurrent requests. Observed in nestjs-audit.
**Fix:** Pass all context as parameters. Use AsyncLocalStorage for request-scoped state, never instance fields.

### 5. Closed Transport / Storage Systems
**Problem:** Hardcoding storage backends or transport names with string-interpolated dynamic imports. Observed in nestjs-audit — only three hardcoded transport names.
**Fix:** Accept transport/storage as interface implementations injected at configuration time. Strategy pattern, not string-based dispatch.

### 6. Audit Recursion
**Problem:** Audit log writes triggering more audit log writes (infinite recursion). Avoided in Directus by setting `accountability: null` on system tables.
**Fix:** Explicitly mark audit log tables/collections as non-auditable. Check for this in the capture layer before creating events.

## Research Trail

### Repositories Surveyed
30+ candidates across 7 architectural clusters. Queries executed via web search covering npm packages, GitHub repositories, open-source SaaS platforms, and code pattern searches for audit log implementations in TypeScript/JavaScript.

### Repositories Analyzed in Depth

| Repository | Why selected | Key files read |
|-----------|-------------|----------------|
| retracedhq/retraced | Most complete open-source dedicated audit log service (TypeScript) | `src/models/event/`, `src/handlers/createEvent.ts`, `src/_processor/`, `retraced-js/src/event.ts`, `src/handlers/graphql/schema.ts` |
| directus/directus | Best-documented dual-table (activity + revision) pattern | `api/src/services/items.ts`, `api/src/services/activity.ts`, `api/src/services/revisions.ts`, `packages/constants/src/activity.ts` |
| Infisical/infisical | Multi-tenant SaaS with typed events, retention, streaming, ClickHouse dual-write | `backend/src/ee/services/audit-log/audit-log-types.ts`, `audit-log-service.ts`, `audit-log-queue.ts`, `audit-log-dal.ts`, `audit-log-clickhouse-dal.ts`, `audit-log-stream-service.ts` |
| BemiHQ/bemi-prisma | Unique hybrid: ORM context injection + PostgreSQL CDC via WAL | `src/index.ts`, `src/pg-utils.ts`, `src/pg.ts`, `src/cli.ts`, plus `bemi-io/core/src/stitching.ts`, `core/src/entities/Change.ts` |
| zitadel/zitadel | Gold standard event-sourced audit trail (Go, architecture transferable) | `internal/eventstore/aggregate.go`, `event.go`, `eventstore.go`, `search_query.go`, `internal/repository/user/human.go` |
| kibae/typeorm-auditing | Clean ORM decorator/subscriber pattern | `src/auditing-subscriber.ts`, `src/decorator/auditing-entity.decorator.ts`, `src/test/` |
| appstellar-team/nestjs-audit | Decorator-based framework integration with transports | `lib/audit.module.ts`, `lib/audit.service.ts`, `lib/decorators/audit.decorator.ts`, `lib/interceptors/audit.interceptor.ts`, `lib/transports/` |

### Recommended Further Reading

- **retracedhq/retraced** — The most complete open-source audit log service. Study the event model, async pipeline, and multi-tenant scoping.
- **Infisical/infisical** — Best example of enterprise SaaS audit logs: typed events, retention policies, ClickHouse dual-write, SIEM streaming.
- **directus/directus** — Elegant dual-table pattern (activity + revision) with transactional consistency and revert capability.
- **zitadel/zitadel** — If considering event sourcing: study the aggregate/event/projection architecture for audit-by-construction.
- **BemiHQ/bemi-prisma** — Novel CDC approach worth understanding for the SQL-comment-to-WAL context bridge pattern, even if you don't adopt the full infrastructure.
