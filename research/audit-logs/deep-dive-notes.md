# Deep Dive Notes: Audit Logs

## Repository Analysis

---

### retracedhq/retraced

**Repo:** https://github.com/retracedhq/retraced
**Files read:** `README.md`, `src/models/event/index.ts`, `src/models/event/canonicalize.ts`, `src/models/event/search.ts`, `src/models/environment/index.ts`, `src/models/api_token/index.ts`, `src/models/viewer_descriptor/create.ts`, `src/models/deletion_request/index.ts`, `src/controllers/PublisherController.ts`, `src/handlers/createEvent.ts`, `src/handlers/createViewerDescriptor.ts`, `src/handlers/graphql.ts`, `src/handlers/graphql/index.ts`, `src/handlers/graphql/handler.ts`, `src/handlers/graphql/schema.ts`, `src/security/Authenticator.ts`, `src/security/scope.ts`, `src/persistence/pg.ts`, `src/_processor/index.ts`, `src/_processor/workers/normalizeEvent.ts`, `src/_processor/workers/saveEventToElasticsearch.ts`, `src/_processor/workers/ElasticsearchIndexRotator.ts`, `retraced-js/src/event.ts`, `migrations/pg/`

**Approach in one sentence:** A dedicated audit log microservice that ingests events via a REST Publisher API, persists raw events to PostgreSQL as ingest tasks, then asynchronously normalizes, geo-enriches, and indexes them into per-tenant Elasticsearch indices via an NSQ message queue pipeline, exposing query via GraphQL with an embeddable viewer component and SHA-256 canonical hashing for tamper evidence.

**Key abstractions:**
- **Event (EventInternal → RetracedEvent)**: Core data model — `action`, `crud` (c/r/u/d), `actor`, `target`, `group`, `source_ip`, `fields`, `metadata`, `external_id`, `is_failure`, `is_anonymous`. Defined in client lib and extended server-side with `id`, `created`, `component`, `version`.
- **Project / Environment**: Multi-tenancy unit — a Project contains Environments (e.g. production/staging). Every API token is scoped to exactly one `(projectId, environmentId)` pair. Elasticsearch indices aliased as `retraced.{projectId}.{environmentId}.current`.
- **ApiToken**: Bearer token scoped to `(projectId, environmentId)`. Publisher API authenticates every request by validating the token belongs to the claimed project.
- **Scope**: `{projectId, environmentId, groupId?, targetId?}` — restricts GraphQL queries. Viewer descriptor further narrows scope by group and optional target.
- **ingest_task**: PostgreSQL table as durable ingestion queue — stores `original_event`, `normalized_event`, `compressed_event`, `project_id`, `environment_id`, `new_event_id`, `received`.
- **EventCreater**: Dual-persist strategy — writes to PG "backlog" table immediately, publishes to NSQ as fallback after ~80% of timeout. Whichever succeeds first wins.
- **NSQ Pipeline (_processor)**: Fan-out message queue: `raw_events` → `normalizeEvent` → `normalized_events` → fan-out to `saveEventToElasticsearch`, `saveActiveActor`, `saveActiveGroup`, `streamEvent`, `indexEvent`. Plus scheduled workers for index rotation, backlog clearing, geo-data updates, email reports.
- **ElasticsearchIndexRotator**: Daily creates new ES indices per environment, rotates write aliases while keeping search alias spanning all historical indices.
- **ViewerDescriptor**: Short-lived token scoped to `(projectId, environmentId, groupId, actorId)` with optional target restriction. Enables embeddable log viewer for end-customers.
- **Canonical Hash (computeHash)**: Deterministic SHA-256 hash of event fields. Returned at ingestion time so caller can independently verify event integrity.
- **GraphQL Search**: Structured search operators (`action:`, `crud:`, `actor.id:`, `target.id:`, `location:`, date ranges), cursor-based pagination, aggregation counts by action or group. DoS protections.

**Essential code pattern** (from `retraced-js/src/event.ts`):
```typescript
export interface EventInternal {
  action: string;
  group?: Group;
  crud?: CRUD;
  actor?: Actor;
  target?: Target;
  source_ip?: string;
  description?: string;
  is_failure?: boolean;
  is_anonymous?: boolean;
  fields?: EventFields;
  external_id?: string;
  metadata?: EventFields;
}

export function computeHash(event: Event, id: string): { hashResult: string; hashTarget: string } {
  for (const fieldName of requiredFields) {
    if (_.isEmpty(_.get(event, fieldName))) {
      throw new Error(`Canonicalization failed: missing required event attribute '${fieldName}'`);
    }
  }
  const hashTarget = buildHashTarget(event, id);
  const hasher = crypto.createHash("sha256");
  hasher.update(hashTarget);
  const hashResult = hasher.digest("hex");
  return { hashResult, hashTarget };
}

export function buildHashTarget(event: Event, id: string): string {
  let canonicalString = "";
  canonicalString += `${encodePassOne(id)}:`;
  canonicalString += `${encodePassOne(event.action)}:`;
  canonicalString += _.isEmpty(event.target) ? ":" : `${encodePassOne(event.target.id)}:`;
  canonicalString += _.isEmpty(event.actor) ? ":" : `${encodePassOne(event.actor.id)}:`;
  canonicalString += _.isEmpty(event.group) ? ":" : `${encodePassOne(event.group.id)}:`;
  canonicalString += _.isEmpty(event.source_ip) ? ":" : `${encodePassOne(event.source_ip)}:`;
  canonicalString += event.is_failure ? "1:" : "0:";
  canonicalString += event.is_anonymous ? "1:" : "0:";
  if (!event.fields) {
    canonicalString += ":";
  } else {
    const sortedKeys = _.keys(event.fields).sort();
    for (const key of sortedKeys) {
      canonicalString += `${encodePassTwo(encodePassOne(key))}=${encodePassTwo(encodePassOne(event.fields[key]))};`;
    }
  }
  return canonicalString;
}
```

**What's non-obvious:**
- The ingestion path uses a race-based dual-persistence strategy: simultaneously writes to PG backlog (immediate) and after delay publishes to NSQ as fallback. The `ingest_task` insert uses `ON CONFLICT DO NOTHING` to deduplicate when both paths succeed.
- Events are stored three times: `original_event` (raw JSON), `normalized_event` (enriched), and `compressed_event` (delta). Triple storage trades disk for reprocessing capability.
- Elasticsearch index rotation happens daily per environment. The `current` write alias points to exactly one index; the search alias fans across all historical indices.

**Strongest at:** Multi-tenant isolation deeply embedded (every token, index alias, query scope bound to project/environment). Embeddable viewer safely exposes logs to end-customers. Async pipeline is composable — adding consumers requires only registering a new NSQ channel. Canonical hashing gives callers cryptographic receipts.

**Weakest at:** No event chaining — SHA-256 covers individual events, no hash chain linking them. Operational complexity (PG + ES + NSQ + GeoIP + multiple worker processes). No built-in retention policy enforcement.

---

### directus/directus

**Repo:** https://github.com/directus/directus
**Files read:** `api/src/services/activity.ts`, `api/src/services/revisions.ts`, `api/src/services/items.ts`, `api/src/services/payload.ts`, `api/src/controllers/activity.ts`, `api/src/controllers/revisions.ts`, `packages/constants/src/activity.ts`, `packages/system-data/src/fields/activity.yaml`, `packages/system-data/src/fields/revisions.yaml`, `packages/system-data/src/collections/collections.yaml`, `packages/system-data/src/relations/relations.yaml`

**Approach in one sentence:** Audit logging embedded directly in the generic `ItemsService` mutation methods via a dual-table pattern — `directus_activity` captures the event envelope (who/what/when) while `directus_revisions` stores full JSON snapshots + deltas, all within the same database transaction as the mutation.

**Key abstractions:**
- **`ItemsService`**: Generic CRUD service ALL collections route through — activity/revision creation is hard-coded inside `createOne()`, `updateMany()`, `deleteMany()`. Every mutation conditionally creates tracking records based on `schema.collections[collection].accountability`.
- **`ActivityService`**: Thin wrapper — `extends ItemsService` with `super('directus_activity')`. No custom logic.
- **`RevisionsService`**: Extends `ItemsService` for `directus_revisions`, adds `revert(pk)` method that reads `revision.data` and calls `updateOne()` to restore state.
- **`PayloadService.prepareDelta()`**: Strips relational/alias fields from mutation payload, returning only scalar DB columns as JSON string for revision `delta`.
- **`accountability` config per collection**: Three-state (`null`, `'activity'`, `'all'`). `null` = no tracking, `'activity'` = activity row only, `'all'` = activity + revision. `directus_activity` itself has `accountability: null` to avoid recursion.
- **`Action` enum**: `create`, `update`, `delete`, `revert`, `version_save`, `comment`, `upload`, `login`, `logout`, `run`, `install`.
- **Parent revision linking**: Nested relational mutations (M2O, O2M, A2O) each create their own revisions, linked via `parent` column.

**Essential code pattern** (from `api/src/services/items.ts`):
```typescript
if (
  opts.skipTracking !== true &&
  this.accountability &&
  this.schema.collections[this.collection]!.accountability !== null
) {
  const { ActivityService } = await import('./activity.js');
  const { RevisionsService } = await import('./revisions.js');

  const activityService = new ActivityService({
    knex: trx,
    schema: this.schema,
  });

  const activity = await activityService.createOne({
    action: Action.CREATE,
    user: this.accountability!.user,
    collection: this.collection,
    ip: this.accountability!.ip,
    user_agent: this.accountability!.userAgent,
    origin: this.accountability!.origin,
    item: primaryKey,
  });

  if (this.schema.collections[this.collection]!.accountability === 'all') {
    const revisionsService = new RevisionsService({
      knex: trx,
      schema: this.schema,
    });

    const revisionDelta = await payloadService.prepareDelta(payloadAfterHooks);

    const revision = await revisionsService.createOne({
      activity: activity,
      collection: this.collection,
      item: primaryKey,
      data: revisionDelta,
      delta: revisionDelta,
    });

    const childrenRevisions = [...revisionsM2O, ...revisionsA2O, ...revisionsO2M];
    if (childrenRevisions.length > 0) {
      await revisionsService.updateMany(childrenRevisions, { parent: revision });
    }
  }
}
```

**What's non-obvious:**
- Tracking is inline in every mutation method — not middleware, hooks, or decorators. Services are dynamically imported (`await import(...)`) inside the transaction block, likely for circular dependency avoidance.
- For updates, `data` = post-mutation snapshot (re-read from DB), `delta` = changed fields from input. For creates, both are identical. Reverts always use `data` (full snapshot).
- No built-in retention/cleanup mechanism — rows accumulate indefinitely.

**Strongest at:** Transactional consistency (activity/revision in same transaction as mutation). Deep relational tracking (nested mutations get linked revision trees). Zero-config universality (any collection gets auditing via `accountability` setting). Revert capability via snapshots.

**Weakest at:** Storage growth (full JSON snapshots, no retention). Performance coupling (2-3 extra INSERTs per mutation, synchronous in transaction). No diff algorithm (delta is input payload, not actual diff). Rigid inline architecture.

---

### Infisical/infisical

**Repo:** https://github.com/Infisical/infisical
**Files read:** `backend/src/ee/services/audit-log/audit-log-types.ts`, `backend/src/ee/services/audit-log/audit-log-service.ts`, `backend/src/ee/services/audit-log/audit-log-dal.ts`, `backend/src/ee/services/audit-log/audit-log-queue.ts`, `backend/src/ee/services/audit-log/audit-log-clickhouse-dal.ts`, `backend/src/ee/services/audit-log-stream/audit-log-stream-service.ts`, `backend/src/ee/services/audit-log-stream/audit-log-stream-enums.ts`, `backend/src/ee/services/audit-log-stream/audit-log-stream-fns.ts`, `backend/src/db/schemas/audit-logs.ts`, `backend/src/db/schemas/audit-log-streams.ts`, `backend/src/server/plugins/audit-log.ts`, `backend/src/server/routes/v3/deprecated-secret-router.ts`

**Approach in one sentence:** Manually-called audit log creation at every route handler, pushed asynchronously through a BullMQ queue into Postgres (with TTL-based expiry), dual-written to ClickHouse for enterprise query performance, and optionally streamed to external SIEM providers (Datadog, Splint, Azure, Cribl, custom HTTP).

**Key abstractions:**
- **`EventType` enum** (~300+ entries): Flat string enum covering every auditable action. Each type has a corresponding typed metadata interface via discriminated union.
- **`TCreateAuditLogDTO`**: Creation shape — `{ event: Event, actor: Actor, orgId?, projectId? } & BaseAuthData`. Actor is union of `UserActor | IdentityActor | ServiceActor | ScimClientActor | PlatformActor`.
- **`auditLogServiceFactory`**: Thin service with `createAuditLog` (validates, pushes to queue) and `listAuditLogs` (dispatches to ClickHouse or Postgres DAL).
- **`auditLogQueueServiceFactory`**: BullMQ queue worker — resolves orgId, computes `expiresAt` from license plan's `auditLogsRetentionDays`, inserts into Postgres, dual-writes to ClickHouse, streams to external SIEM.
- **`auditLogDAL`**: Postgres DAL with raw SQL using JSONB `@>` operators for filtering `eventMetadata`/`actorMetadata`. `pruneAuditLog` batch-deletes expired rows (10k/batch, 3 retries).
- **`clickhouseAuditLogDAL`**: Optional ClickHouse DAL for read queries at enterprise scale.
- **`injectAuditLogInfo` Fastify plugin**: Request-scoped hook decorating every request with `req.auditLogInfo` containing `{ actor, ipAddress, userAgent, userAgentType }`.
- **Audit log stream subsystem**: Org-scoped streaming config per provider. KMS-encrypted credentials. Fires all configured streams via `Promise.allSettled`.

**Essential code pattern** (from `audit-log-queue.ts`):
```typescript
queueService.start(QueueName.AuditLog, async (job) => {
  const { actor, event, ipAddress, projectId, userAgent, userAgentType } = job.data;
  let { orgId } = job.data;
  const MS_IN_DAY = 24 * 60 * 60 * 1000;
  let project: TProjects | undefined;

  if (!orgId) {
    project = await projectDAL.findById(projectId as string);
    orgId = project.orgId;
  }

  const plan = await licenseService.getPlan(orgId);
  if (plan.auditLogsRetentionDays !== 0) {
    const ttlInDays =
      project?.auditLogsRetentionDays && project.auditLogsRetentionDays < plan.auditLogsRetentionDays
        ? project.auditLogsRetentionDays
        : plan.auditLogsRetentionDays;
    const ttl = ttlInDays * MS_IN_DAY;

    const auditLog = await auditLogDAL.create({
      actor: actor.type,
      actorMetadata: actor.metadata,
      userAgent, projectId, projectName: project?.name,
      ipAddress, orgId,
      eventType: event.type,
      expiresAt: new Date(Date.now() + ttl),
      eventMetadata: event.metadata,
      userAgentType
    });
    await auditLogStreamService.streamLog(orgId, auditLog);
  }
});
```

Callsite pattern from route handlers:
```typescript
await server.services.auditLog.createAuditLog({
  projectId,
  ...req.auditLogInfo,
  event: {
    type: EventType.CREATE_SECRET,
    metadata: {
      environment: req.body.environment,
      secretPath: req.body.secretPath,
      secretId: secret.id,
      secretKey: req.params.secretName,
      secretVersion: secret.version
    }
  }
});
```

**What's non-obvious:**
- Completely manual — every route handler explicitly calls `createAuditLog`. No middleware/interceptor auto-captures. ~300+ event types each have bespoke callsites.
- Retention is license-gated and dual-layered: org license sets max, projects can opt shorter. When `auditLogsRetentionDays === 0`, the entire insert is skipped.
- `expiresAt` computed at write time, pruned by batch job — not database-level TTL.
- ClickHouse is pure read optimization — always writes to Postgres first. Config flag routes queries.
- `DISABLE_AUDIT_LOG_GENERATION` env var silently drops all events; `DISABLE_AUDIT_LOG_STORAGE` allows create flow (streaming works) but returns fake record.

**Strongest at:** Granularity and type safety (300+ typed events with per-event metadata, filterable via JSONB GIN indexes). Tiered storage (PG for writes + ClickHouse for analytics). External SIEM streaming (Datadog, Splunk, Azure, Cribl with KMS-encrypted credentials).

**Weakest at:** Maintenance burden of manual audit calls (no compile-time guarantee a route is audited). Pruning is application-level batch delete (slow on large tables). No automatic capture fallback.

---

### BemiHQ/bemi-prisma

**Repo:** https://github.com/BemiHQ/bemi-prisma
**Files read:** `src/index.ts`, `src/pg-utils.ts`, `src/pg.ts`, `src/cli.ts`, `src/logger.ts`, `src/conversion.ts`, `src/pg.spec.ts`, `README.md`. Also from bemi-typeorm: `src/index.ts`, `src/entities/Change.ts`, `src/commands/migration-helpers.ts`. Also from bemi-io: `core/src/stitching.ts`, `core/src/fetched-record.ts`, `core/src/ingestion.ts`, `core/src/entities/Change.ts`, `core/src/nats.ts`, `worker/src/index.ts`, `worker/application.properties`.

**Approach in one sentence:** Injects app context (userId, endpoint) as a SQL comment appended to write queries, extracted by a PostgreSQL BEFORE trigger that emits it into the WAL via `pg_logical_emit_message()`, where a Debezium CDC worker stitches it with the actual row-level change captured from WAL replication.

**Key abstractions:**
- **AsyncLocalStorage context store**: Binds app context to current async execution. Express middleware, Apollo plugin, tRPC middleware, and manual `setBemiContext`/`mergeBemiContext` all feed into it.
- **SQL comment encoding**: Context serialized as `/*Bemi {"userId":1,...} Bemi*/`. Configurable affix. Max ~1MB. Contract between app and DB trigger.
- **Prisma extension with transaction compaction**: `$extends` intercepts writes, wraps in `$transaction([contextComment, query])`. Patched PG adapter compacts to single statement avoiding transaction overhead.
- **PostgreSQL BEFORE trigger**: `_bemi_row_trigger_func()` fires BEFORE INSERT/UPDATE/DELETE. Extracts JSON from `current_query()` via `split_part`. Calls `pg_logical_emit_message(true, '_bemi', metadata)` to emit to WAL.
- **Debezium CDC pipeline**: Connects to PG logical replication, captures row changes, routes through NATS JetStream.
- **Stitching engine**: Matches context MESSAGE + data change by `transactionId`. Unpaired changes stored without context.
- **Change entity**: Stores `primary_key`, `before` (JSON), `after` (JSON), `context` (JSON), `database`, `schema`, `table`, `operation`, `committedAt`, `transactionId`, `position`. GIN indexed on context/before/after.

**Essential code pattern** (from `src/index.ts` and `src/cli.ts`):
```typescript
// APP SIDE: Prisma extension intercepts writes and appends context as SQL comment
const prisma = (originalPrisma as any).$extends({
  query: {
    async $allOperations({ args, query, operation, model }: any) {
      if (!WRITE_OPERATIONS.includes(operation)) return query(args)
      const context = currentBemiContext()
      if (!context || context.constructor !== Object) return query(args)
      const contextComment = contextToSqlComment(context)
      if (contextComment.length > MAX_CONTEXT_SIZE) return query(args)
      const [, result] = await prisma.$transaction([
        prisma.$executeRawUnsafe(contextComment),
        query(args),
      ]);
      return result
    },
  },
})

// CONTEXT ENCODING
export const contextToSqlComment = (context: any): string => {
  return `/*${SQL_COMMENT_AFFIX} ${JSON.stringify(context)} ${SQL_COMMENT_AFFIX}*/`
}

// DB SIDE: PostgreSQL trigger extracts context and emits to WAL
// CREATE OR REPLACE FUNCTION _bemi_row_trigger_func() RETURNS TRIGGER AS $$
// DECLARE _bemi_metadata TEXT;
// BEGIN
//   SELECT split_part(split_part(current_query(), '/*Bemi ', 2), ' Bemi*/', 1)
//     INTO _bemi_metadata;
//   IF _bemi_metadata <> '' THEN
//     PERFORM pg_logical_emit_message(true, '_bemi', _bemi_metadata);
//   END IF;
//   IF (TG_OP = 'DELETE') THEN RETURN OLD; ELSE RETURN NEW; END IF;
// END; $$ LANGUAGE plpgsql;
```

**What's non-obvious:**
- The Prisma adapter is a full fork of `@prisma/adapter-pg`, not a lightweight wrapper. ~300 lines of patched code. Must track upstream changes.
- Transaction compaction is the critical optimization — collapses 4 round-trips (BEGIN/comment/query/COMMIT) into one statement.
- `pg_logical_emit_message()` is the linchpin — emits arbitrary WAL message without table rows. Worker matches context + data change by transactionId.
- Raw SQL outside ORM still captured — just without app context.

**Strongest at:** Zero schema changes (no audit tables in source DB). 100% capture reliability (WAL-based, catches even raw SQL). Separation of concerns (audit data in separate destination DB). Framework-agnostic context injection (Express, Apollo, Next.js, tRPC).

**Weakest at:** Forked driver adapter maintenance (must track Prisma upstream). Context-to-change stitching is eventually consistent (seconds delay). No built-in multi-tenancy. Heavy self-hosting infrastructure (Debezium + NATS + worker). `current_query()` parsing is brittle (size limits, pattern collision risk).

---

### zitadel/zitadel

**Repo:** https://github.com/zitadel/zitadel
**Files read:** `internal/eventstore/event.go`, `internal/eventstore/event_base.go`, `internal/eventstore/aggregate.go`, `internal/eventstore/eventstore.go`, `internal/eventstore/write_model.go`, `internal/eventstore/read_model.go`, `internal/eventstore/search_query.go`, `internal/eventstore/subscription.go`, `internal/eventstore/unique_constraint.go`, `internal/eventstore/field.go`, `internal/eventstore/version.go`, `internal/eventstore/v3/event.go`, `internal/eventstore/v3/push.go`, `internal/eventstore/v3/push.sql`, `internal/eventstore/handler/v2/handler.go`, `internal/repository/user/aggregate.go`, `internal/repository/user/user.go`, `internal/repository/user/human.go`, `internal/repository/user/eventstore.go`

**Approach in one sentence:** Every state change is an immutable event appended to a single PostgreSQL `events2` table, with current state derived on-demand through reducer functions (projections), making the event log simultaneously the audit trail and the system of record.

**Key abstractions:**
- **Aggregate** (`ID`, `Type`, `ResourceOwner`, `InstanceID`, `Version`): Domain boundary grouping related events by resource type. `ResourceOwner` = org scope, `InstanceID` = tenant scope.
- **Command** (interface): Write-side intent — carries `Payload()`, `UniqueConstraints()`, `Fields()`, and aggregate reference.
- **Event** (interface): Stored immutable fact — adds `Sequence()`, `CreatedAt()`, `Position()` (global ordering).
- **BaseEvent** (struct): Concrete metadata carrier: aggregate reference, event type string, creator, service name, timestamps, sequence, position, JSON payload.
- **WriteModel**: Command-side reducer replaying events for validation before pushing new commands.
- **ReadModel**: Query-side reducer for projections, tracks `Position` for resume.
- **SearchQueryBuilder**: Fluent event query builder — filters by aggregate type/ID, event type, resource owner, instance ID, editor user, creation date, position.
- **Projection Handler**: Subscribes to aggregate/event types, processes events into denormalized tables, tracks position per instance, handles retries and dead-letter.

**Essential code pattern** (from aggregate, command, event definitions):
```go
// Aggregate: the multi-tenant domain boundary
type Aggregate struct {
    ID            string        `json:"id"`
    Type          AggregateType `json:"type"`
    ResourceOwner string        `json:"resourceOwner"`
    InstanceID    string        `json:"instanceId"`
    Version       Version       `json:"version"`
}

// Command is the intent to store an event
type Command interface {
    Aggregate() *Aggregate
    Creator() string
    Type() EventType
    Revision() uint16
    Payload() any
    UniqueConstraints() []*UniqueConstraint
}

// Event is a stored, immutable fact
type Event interface {
    Aggregate() *Aggregate
    Creator() string
    Type() EventType
    Sequence() uint64
    CreatedAt() time.Time
    Position() decimal.Decimal
    Unmarshal(ptr any) error
}

// Concrete domain event
type HumanAddedEvent struct {
    eventstore.BaseEvent `json:"-"`
    UserName             string              `json:"userName"`
    FirstName            string              `json:"firstName,omitempty"`
    LastName             string              `json:"lastName,omitempty"`
    EmailAddress         domain.EmailAddress `json:"email,omitempty"`
}

// Hierarchical event type naming
const (
    HumanAddedType      = "user.human.added"
    HumanRegisteredType = "user.human.selfregistered"
    UserLockedType      = "user.locked"
    UserRemovedType     = "user.removed"
)
```

**What's non-obvious:**
- Dual ordering: per-aggregate `sequence` (for aggregate consistency) AND global `position` (decimal, for cross-aggregate ordering in projections).
- No separate audit table — `events2` IS the audit log. The Event API queries the same table that drives application state.
- `init()`-based type registry creates compile-time-complete global event type → mapper function registry.

**Strongest at:** Audit completeness by construction (impossible to change state without an event). Multi-tenant isolation (`InstanceID` + `ResourceOwner` enforced everywhere). Query flexibility (filter by any event/aggregate dimension).

**Weakest at:** Read performance at scale (state replay or eventually-consistent projections). Event schema evolution (must maintain mappers for all historical event shapes). Unbounded storage growth (events never deleted).

---

### kibae/typeorm-auditing

**Repo:** https://github.com/kibae/typeorm-auditing
**Files read:** `src/auditing-subscriber.ts`, `src/decorator/auditing-entity.decorator.ts`, `src/test/entity/case1.ts`, `src/test/entity/case2.ts`, `src/test/entity/case3.ts`, `src/test/entity/case4.ts`, `src/test/case1.spec.ts`, `src/test/test-common.ts`, `package.json`, `README.md`

**Approach in one sentence:** A class decorator that clones an entity's TypeORM column metadata into a parallel `_audit` table and a global EventSubscriber that copies the full entity snapshot into that table on every insert, update, or delete.

**Key abstractions:**
- **`@AuditingEntity(OriginEntity, options?)` decorator**: Reads TypeORM `getMetadataArgsStorage()`, iterates every column/relation/joinColumn in origin's inheritance tree, re-registers as nullable on audit target. Adds `_seq` (auto-increment PK), `_action` (varchar), `_modifiedAt`. Uses `Object.setPrototypeOf` to break inheritance chain.
- **`AuditingSubscriber` (EventSubscriber)**: Single `EntitySubscriberInterface` with static `subscribers` array mapping origin→audit. Hooks `afterInsert`, `afterUpdate`, `afterRemove`, `afterSoftRemove`. Saves via transactional `EntityManager`.
- **`AuditingAction` enum**: `Create | Update | Delete`.
- **`AuditingEntityDefaultColumns` interface**: Declares `_seq`, `_action`, `_modifiedAt`.

**Essential code pattern** (from `src/auditing-subscriber.ts`):
```typescript
@EventSubscriber()
export class AuditingSubscriber implements EntitySubscriberInterface {
  private static subscribers: Array<{ origin: Function; target: Function }> = [];

  static Subscribe(origin: Function, target: Function) {
    AuditingSubscriber.subscribers.push({ origin, target });
  }

  private async saveHistory(entityType: Function | string, manager: EntityManager,
    entity: any, action: AuditingAction): Promise<void> {
    const target = AuditingSubscriber.subscribers.find(
      (item) => item.origin === entityType
    )?.target;
    if (!target) return;

    if (MetadataUtils.getInheritanceTree(target).includes(BaseEntity))
      await manager.save((target as typeof BaseEntity).create({ ...entity, _action: action }));
    else {
      const replica = new (target as any as ClassType)();
      Object.assign(replica, { ...entity, _action: action });
      await manager.save(target, replica);
    }
  }

  async afterInsert(event: InsertEvent<any>) {
    return this.saveHistory(event.metadata.target, event.manager, event.entity, AuditingAction.Create);
  }
  async afterUpdate(event: UpdateEvent<any>) {
    return this.saveHistory(event.metadata.target, event.manager, event.entity, AuditingAction.Update);
  }
  async afterRemove(event: RemoveEvent<any>) {
    return this.saveHistory(event.metadata.target, event.manager, event.databaseEntity, AuditingAction.Delete);
  }
  async afterSoftRemove(event: SoftRemoveEvent<any>) {
    return this.afterRemove(event);
  }
}
```

**What's non-obvious:**
- Uses `Object.setPrototypeOf(target, AbstractAuditingBaseEntity)` to deliberately break the JS prototype chain — audit entity `extends OriginalEntity` is a lie at runtime. Prevents inheriting indexes/constraints/listeners from origin.
- All origin columns re-registered as `nullable: true`; PKs lose `primary`/`generated` attributes.
- Uses `event.manager` (transactional), so audit writes participate in same transaction — audit failure rolls back the original operation.

**Strongest at:** Zero-touch auditing — existing entity code needs no changes. Column schema changes auto-propagate via TypeORM `synchronize`. Supports deep inheritance, relations, join columns.

**Weakest at:** No built-in user/actor context mechanism. Stores full snapshots, not diffs. No tenant isolation, request correlation, or IP tracking. Relies on undocumented TypeORM `getMetadataArgsStorage()` API. `afterUpdate` may receive partial entity (only changed fields).

---

### appstellar-team/nestjs-audit

**Repo:** https://github.com/appstellar-team/nestjs-audit
**Files read:** `lib/index.ts`, `lib/audit.module.ts`, `lib/audit.service.ts`, `lib/http-method-mapper.ts`, `lib/decorators/audit.decorator.ts`, `lib/interceptors/audit.interceptor.ts`, `lib/interfaces/audit-params.interface.ts`, `lib/interfaces/audit.interface.ts`, `lib/interfaces/transports.interface.ts`, `lib/transports/console.transport.ts`, `lib/transports/mongoose.transport.ts`, `lib/transports/sns.transport.ts`, `package.json`, `README.md`

**Approach in one sentence:** A thin decorator-driven audit layer where `@Audit()` composes `SetMetadata` + `UseInterceptors` to attach an RxJS-based interceptor that captures request outcomes and fans them out to pluggable transports (Console, Mongoose, SNS).

**Key abstractions:**
- **`@Audit(params?)` decorator**: Composed decorator stamping per-route metadata (action, entity, userId callback) via `SetMetadata` and attaching `AuditInterceptor` via `UseInterceptors`. Class or method level.
- **`AuditInterceptor`**: NestJS `NestInterceptor` reading metadata via `Reflector.getAllAndOverride`, tapping RxJS response observable — `tap()` for success, `catchError()` for failure.
- **`AuditService`**: Singleton holding transports, defaults, logErrors flag. Merges per-route params with service defaults, fans out `AuditData` to all transports via `Promise.all`.
- **`Transport` interface**: `emit(data: AuditData): void`. Three built-in: Console, Mongoose, SNS.
- **`AuditData`**: `{ userId, action, objectId, entity, outcome, error, date }`. Action defaults to HTTP method.
- **`AuditModule.forRoot(config)`**: DynamicModule factory creating `AuditService`, iterating transports.

**Essential code pattern** (from `lib/decorators/audit.decorator.ts` and `lib/interceptors/audit.interceptor.ts`):
```typescript
export function Audit(params?: AuditParams) {
  return applyDecorators(
    SetMetadata('params', params),
    UseInterceptors(AuditInterceptor),
  );
}

@Injectable()
export class AuditInterceptor implements NestInterceptor {
  constructor(
    @Inject(AuditService) private audit: AuditService,
    @Inject(Reflector.name) private reflector: Reflector,
  ) {}

  async intercept(context: ExecutionContext, next: CallHandler): Promise<Observable<any>> {
    const req = context.switchToHttp().getRequest();
    const params = this.reflector.getAllAndOverride<AuditParams>('params', [
      context.getHandler(),
      context.getClass(),
    ]);
    return next.handle().pipe(
      catchError(async (err) => {
        if (this.audit.logErrors)
          await this.audit.log({ params, outcome: Outcome.FAILURE, err }, req);
        throw err;
      }),
      tap(async () => {
        await this.audit.log({ params, outcome: Outcome.SUCCESS }, req);
      }),
    );
  }
}
```

**What's non-obvious:**
- Transports loaded via dynamic string-interpolated `import()` — custom transports cannot be added without forking.
- `AuditService` is mutable singleton — `setAction()` creates race condition under concurrent requests.
- Mongoose transport creates its own standalone connection on every emit, not reusing app's connection pool.
- Failed requests only audited when `logErrors: true` is explicitly set.

**Strongest at:** Minimal adoption cost — single `@Audit()` decorator per route. Three-tier config cascade (module → service → decorator).

**Weakest at:** No payload/diff capture (records who/what/when but not what changed). Transport extensibility is closed (only three hardcoded names). Shared mutable state creates race conditions. No tenant/correlation context, IP, or request metadata.

---

## Cross-Repository Synthesis

### Universal Patterns

Every good audit log implementation shares these elements regardless of approach:

1. **Actor-Action-Target event model**: All implementations converge on some form of "who did what to what" — `{ actor, action, target, timestamp }` plus context (IP, user-agent). The exact field names vary but the schema is universal.

2. **Structured metadata/context alongside core fields**: Core fields are fixed and queryable (actor, action, target, timestamp). Variable event-specific data goes in a flexible metadata/fields/payload object (JSONB, JSON, or typed struct).

3. **Immutability / append-only semantics**: All production-grade implementations treat audit records as append-only. None support UPDATE on audit rows. DELETE is either forbidden or gated behind a ceremony (Retraced's deletion_request with confirmation).

4. **Multi-tenant scoping is mandatory for SaaS**: Every SaaS implementation scopes audit data by tenant. The exact scoping varies (project/environment in Retraced, orgId/projectId in Infisical, instanceId/resourceOwner in ZITADEL) but the pattern of tenant-bound queries and isolation is universal.

5. **User context injection is a solved problem with CLS/AsyncLocalStorage**: Passing the current user's identity from the HTTP layer to the audit capture layer uses AsyncLocalStorage (Node.js) or CLS. This is used in Bemi, can be applied to any ORM plugin approach, and is the standard pattern.

6. **Async write path for production**: Synchronous in-transaction writes (Directus, typeorm-auditing) are simpler but create performance coupling. Production SaaS systems (Infisical, Retraced) move audit writes to background queues (BullMQ, NSQ) to decouple write latency.

### Key Decision Points

1. **Capture strategy: Explicit vs. Automatic vs. Database-level**
   - *Explicit* (Infisical): Manual `createAuditLog()` calls in every handler. Maximum control over what's logged and metadata richness, but maintenance burden grows linearly with feature surface. Risk of missing events.
   - *Automatic* (typeorm-auditing, Directus): ORM hooks/middleware capture all data changes. Zero manual effort, but limited to ORM-mediated changes and harder to add custom metadata.
   - *Database-level* (Bemi): WAL/trigger-based CDC catches everything including raw SQL. 100% reliable but requires infrastructure (Debezium, NATS) and context injection is complex.
   - **Choice driver**: How critical is completeness vs. richness of metadata? Explicit gives the richest events. Automatic gives the most reliable coverage within the ORM. Database-level gives absolute completeness.

2. **Storage: Embedded table vs. Separate service**
   - *Embedded* (Directus, Infisical): Audit tables in the same database. Simpler deployment, transactional consistency possible, but storage growth competes with application data.
   - *Separate service* (Retraced): Dedicated microservice with its own storage. Better separation, can use specialized search (Elasticsearch), but adds network hops and deployment complexity.
   - **Choice driver**: Team size and scale. Embedded works well up to moderate scale. Separate service when audit querying needs diverge from application needs (full-text search, retention policies, customer-facing viewers).

3. **Synchronous vs. Asynchronous write path**
   - *Synchronous* (Directus, typeorm-auditing): In same transaction. Guaranteed consistency but adds latency.
   - *Asynchronous* (Infisical via BullMQ, Retraced via NSQ): Fire-and-forget to queue. Better performance but introduces eventual consistency.
   - **Choice driver**: Is the audit log's consistency guarantee worth the latency? For compliance (SOC 2), async with a durable queue is acceptable. For undo/revert features, synchronous may be needed.

4. **Event granularity: Action-level vs. Field-level**
   - *Action-level* (Retraced, nestjs-audit): "User updated resource X". No details about what changed.
   - *Field-level* (Directus revisions, Bemi changes): Full before/after snapshots or deltas showing which fields changed.
   - **Choice driver**: Do users need to see what changed, or just that something changed? Compliance often requires field-level. Simple activity feeds can use action-level.

5. **Retention: Application-level vs. Database-level**
   - *Application-level* (Infisical): `expiresAt` computed at write time, batch-deleted by a cron job.
   - *Database-level*: PostgreSQL table partitioning by date, dropping old partitions. Not seen in these repos but a known pattern.
   - *None* (Directus, ZITADEL): Events accumulate forever.
   - **Choice driver**: Compliance requirements (GDPR right to deletion, SOC 2 retention). SaaS pricing tiers (Lago, Infisical use retention as a monetization lever).

### Anti-Patterns

1. **Mixing audit log with system of record (unless fully event-sourced)**: Directus stores revisions and application data in the same transaction and tables, making it impossible to independently scale or retain audit data. If you're not doing full event sourcing (like ZITADEL), keep audit tables separate from application tables.

2. **Full snapshots without retention**: typeorm-auditing copies every column of every entity on every change — with wide tables and frequent updates, the audit table quickly dwarfs the source. Without a retention policy, this becomes the dominant storage cost.

3. **Mutable singleton audit service**: nestjs-audit's `AuditService` stores state (action, getUserId) as instance fields that get overwritten per-request, creating race conditions. Audit event construction should be stateless, passing all context as parameters.

4. **Closed transport systems**: Hardcoding transport names and using string-interpolated dynamic imports (nestjs-audit) makes the system non-extensible without forking. Transports should accept interface implementations, not string names.

5. **No automatic capture fallback**: Infisical's purely manual approach means a new endpoint without a `createAuditLog` call is silently un-audited. The safest pattern is automatic baseline capture (ORM-level or middleware-level) with explicit enrichment on top.

6. **Synchronous audit in hot paths**: Directus adds 2-3 synchronous INSERTs per mutation. For high-throughput write paths, this can double latency. The queue-based pattern (Infisical) is better for performance-sensitive paths.
