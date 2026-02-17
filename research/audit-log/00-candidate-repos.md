# Audit Log Research — Candidate Repositories & Approaches

_Research date: 2026-02-16_
_Focus: TypeScript/JavaScript audit log implementations for multi-tenant SaaS_

---

## Repositories Found

### Dedicated Audit Log Systems (standalone services)

1. **retracedhq/retraced** — Full-stack audit log service (TypeScript 97.6%, Kubernetes-deployable, embeddable viewer, Actor/Action/Target model, immutability via hash chain). Maintained by BoxyHQ. Apache-2.0. ~432 stars.
2. **operational-co/operational.co** — Self-hostable event tracking / audit log SaaS platform (Node.js, SDK-based ingestion, dashboard UI, push notifications). AGPL-3.0. ~420 stars.
3. **auditumio/auditum** — Cloud-native audit log management (Go primary, HTTP + gRPC APIs, OpenAPI spec, built-in observability). Apache-2.0. ~61 stars.

### Audit Log Libraries (embed in your app)

4. **tomaslachmann/open-audit** — Lightweight Node.js/TypeScript audit log library with pluggable storage adapters (PostgreSQL, MySQL, SQLite, MongoDB, file-based JSON). npm: `@arcari/open-audit`.
5. **horlabyc/express-audit-logger** — Express middleware for HTTP request/response audit logging (sensitive data masking, path exclusion, pluggable storage providers). npm: `express-audit-logger`.
6. **williamsgqdev/auditlog-ts** — Minimal TypeScript audit logging project. ~3 stars, early stage.
7. **Bayer-Group/json-diff-audit** — JSON object diffing library for audit records (who/when/what changed, before/after values). npm: `json-diff-audit`.
8. **ltwlf/json-diff-ts** — Zero-dependency TypeScript JSON diff library (key-based array diffing, JSONPath, atomic changesets). npm: `json-diff-ts`.
9. **svenschaefer/diff-journal** — Append-only, diff-based journaling for file changes with actor/intent metadata and deterministic replay.

### ORM-Level Audit Plugins

10. **nielsgl/sequelize-paper-trail** — Sequelize plugin that tracks model revision history (version snapshots, user attribution, restore capability). npm: `sequelize-paper-trail`.
11. **Jellyvision/sequelize-logbook** — Sequelize log book / revision history / paper trail plugin.
12. **rofe-dl/mongoose-footprints** — Mongoose plugin for document change tracking and audit logging. Apache-2.0.
13. **valjic1/typeorm-simple-history** — Plug-and-play entity history tracking for TypeORM.
14. **(npm) wr-audit-logger** — Automatic audit logging for Drizzle ORM + PostgreSQL (context via middleware, field exclusion, customizable audit tables). npm: `wr-audit-logger`.

### Event Sourcing Frameworks (audit as a by-product)

15. **event-driven-io/emmett** — Opinionated Event Sourcing framework for Node.js/TypeScript by Oskar Dudycz (PostgreSQL, MongoDB, SQLite, EventStoreDB backends; inline projections). npm: `@event-driven-io/emmett`.
16. **EventStore/EventStore-Client-NodeJS** — Official TypeScript/Node.js client for EventStoreDB (gRPC protocol, append-only event streams). npm: `@eventstore/db-client`.
17. **codeforbreakfast/eventsourcing** — Event sourcing library built on Effect for TypeScript (aggregates, projections, CQRS, PostgreSQL + in-memory stores).
18. **ricofritzsche/eventstore-typescript** — Functional event sourcing with optimistic locking, PostgreSQL persistence, real-time subscriptions.

### Open-Source SaaS Apps with Audit Logs (reference implementations)

19. **logto-io/logto** — Auth infrastructure platform (TypeScript 97.1%) with built-in audit logging of authentication events. Tracks actor, action, IP, user-agent, application context. ~11.5k stars.
20. **twentyhq/twenty** — Open-source CRM (TypeScript 78.5%, NestJS + PostgreSQL + React). Has activity tracking subsystem. ~40k stars.
21. **calcom/cal.com** — Scheduling platform (TypeScript 97.6%, Next.js + Prisma + tRPC). ~40k stars. Monorepo with activity/event patterns.
22. **budibase/budibase** — Low-code platform with built-in audit logs (admin user/app/event tracking, IP/user-agent capture, date filtering, CSV export). ~27.6k stars.
23. **nocodb/nocodb** — Airtable alternative with TypeScript architecture. ~61.9k stars.
24. **appsmith/appsmith** — Low-code platform with JSON-structured audit logs (workspace ops, app lifecycle, datasource config, auth events, user info capture).
25. **medusajs/medusa** — E-commerce platform with event bus architecture (local EventEmitter or Redis/BullMQ). Events carry entity_id + actor_type + metadata. Auditable by design.

### Compliance/Integrity-Focused Services

26. **(SaaS) logsync.dev** — Tamper-proof audit log service with SHA-256 hash chaining, sub-50ms latency, 7 SDK languages, SOC 2/HIPAA/GDPR compliance. Not open source.
27. **(SaaS) blocklogsecurity.com** — Independently verifiable tamper-proof audit logs. Not open source.
28. **(SaaS) workos.com** — Enterprise-ready audit log API with Node.js SDK (`@workos-inc/node`), JSON schema validation, organization-scoped events, log streaming.

### Observability-Adjacent (tracing as audit)

29. **open-telemetry/** (ecosystem) — OpenTelemetry SDK + Collector pipeline can be repurposed for audit logging via structured log records with SHA-256 hashes, exported to append-only storage (S3 Object Lock) + queryable store (Elasticsearch).
30. **hypertrace/hypertrace** — Open-source distributed tracing platform that ingests OTel/Jaeger/Zipkin traces. Can serve as audit trail backend for microservices.

---

## Approaches from Articles

### 1. Dedicated Audit Log Service (API-first)
Deploy a standalone service (like Retraced or WorkOS) that receives audit events via API. Application code sends structured events with Actor, Action, Target, and Context. Service handles storage, immutability, querying, and UI. **Best for**: SaaS products needing embeddable audit viewers for customers.

### 2. ORM/Middleware Interception
Hook into ORM lifecycle events (TypeORM subscribers, Prisma client extensions, Sequelize hooks, Drizzle wrappers) to automatically capture before/after state on every database mutation. **Best for**: CRUD-heavy apps where most auditable actions map to database changes.

### 3. Event Sourcing as Audit Log
Store all state changes as immutable, append-only events. Derive current state via projections. The event store IS the audit log. Emmett and EventStoreDB are TypeScript-native options. **Best for**: Domain-heavy apps where business event history has intrinsic value. **Caveat**: Oskar Dudycz warns this adds complexity — audit logging alone rarely justifies full event sourcing.

### 4. Database Trigger / Temporal Table
Use PostgreSQL triggers + history tables or system-versioned temporal tables. All changes are captured at the database level regardless of application path. **Best for**: Compliance-critical systems where you must capture changes from any source (migrations, direct SQL, background jobs).

### 5. OpenTelemetry Pipeline for Audit
Instrument apps with OTel SDK, emit audit events as structured log records with integrity hashes. Route through OTel Collector to both append-only storage (S3 Object Lock) and queryable store (Elasticsearch). **Best for**: Microservices architectures already using OTel for observability.

### 6. HTTP Request/Response Middleware
Express/NestJS middleware that logs every HTTP request with actor context (from JWT), IP, user-agent, response status, and timing. **Best for**: Simple compliance requirements or API activity logging where request-level granularity suffices.

### 7. Outbox Pattern for Audit
Write audit records in the same database transaction as the business operation (transactional outbox). A separate process publishes them to an audit store. **Best for**: Ensuring audit records are never lost, even if the message broker is temporarily down. Dudycz recommends this over event sourcing for pure audit needs.

### 8. Hash-Chained Immutable Logs
Each audit event includes a SHA-256 hash of its content plus the previous event's hash, creating a tamper-evident chain. Any modification breaks the chain. Used by Logsync, Retraced, and EventSourcingDB. **Best for**: Regulatory compliance (SOC 2, HIPAA, GDPR, PCI DSS) requiring provable immutability.

---

## Key Blog Posts / Articles

### Architecture & Patterns
- **"Audit log with Event Sourcing"** (https://blog.arkency.com/audit-log-with-event-sourcing/) — Argues for stream-based read models linking audit views across bounded contexts.
- **"Let's build an audit log"** by Oskar Dudycz (https://event-driven.io/en/audit_log_event_sourcing/) — Critical take: event sourcing adds complexity beyond audit needs; outbox pattern may suffice. Need to capture intention (commands) not just results (events).
- **"Event Sourcing vs Audit Log"** (https://kurrent.io/blog/event-sourcing-audit) — Distinguishes ES as a persistence model from audit logging as a compliance tool. ES captures every change; audit logs focus on who/what/when.
- **"Implementing Event Sourcing using a Relational Database"** (https://softwaremill.com/implementing-event-sourcing-using-a-relational-database/) — PostgreSQL-based event store with gapless version sequences, JSON event data.

### Compliance & Immutability
- **"How to Build an Immutable Audit Log Pipeline Using OpenTelemetry and Append-Only Storage"** (https://oneuptime.com/blog/post/2026-02-06-immutable-audit-log-pipeline-otel/view) — Three-stage pipeline: OTel collection → Collector processing with SHA-256 → S3 Object Lock + Elasticsearch.
- **"How to Implement Audit Logging"** (https://oneuptime.com/blog/post/2026-01-25-audit-logging/view) — Comprehensive TypeScript AuditEvent interface with actor/source/target/action/result/changes/integrity fields.
- **"Building Audit Logs That Won't Fail Your SOC 2 Audit"** (https://medium.com/@sohail_saifii/building-audit-logs-that-wont-fail-your-soc-2-audit-251013d687c7) — Capture complete context: timestamp, actor, action, resource, changes, method, result.
- **"7 Powerful Forensics-Ready SaaS Logging Patterns"** (https://www.cybersrely.com/forensics-ready-saas-logging-audit-trails/) — Canonical JSON event schema, request ID propagation, actor context extraction from JWT, sensitive field redaction.
- **"Building HIPAA-Compliant Audit Logging from Scratch"** (https://pub.towardsai.net/the-builders-notes-building-hipaa-compliant-audit-logging-from-scratch-968cafd16faa) — HIPAA-specific requirements for audit trail integrity and access logging.
- **"How to Build a SOC 2 Audit Trail from OpenTelemetry Traces and Logs"** (https://oneuptime.com/blog/post/2026-02-06-soc2-audit-trail-opentelemetry/view) — Using OTel traces to satisfy SOC 2 auditor requirements.

### Multi-Tenant SaaS
- **"Designing Multi-Tenant SaaS Isolation"** (https://www.averagedevs.com/blog/multi-tenant-saas-isolation-strategies) — TenantContext type pattern (tenantId, plan, region, roles, requestId), tenant guard middleware.
- **"EF Core Interceptors for Per-Tenant Audit Logging"** (https://bytecrafted.dev/ef-core-saas-audit-logging-savechanges-interceptors/) — Scoped tenant context service ensuring every audit record includes correct tenant_id.
- **"Why does your SaaS application need audit logs?"** (https://boxyhq.com/blog/why-does-your-saas-application-need-audit-logs) — Enterprise customers demand audit logs; positioning as enterprise-readiness feature.

### Framework-Specific Implementation
- **"Time Travel: Bulletproof Audit Logs with Prisma, Postgres, and NestJS"** (https://nestjscourses.com/article/edca3651-9ead-4c30-85d9-a69e296ac427) — Prisma client extensions, NestJS interceptors, PostgreSQL temporal tables.
- **"Building a Comprehensive Audit System in NestJS"** (https://medium.com/@usottah/building-a-comprehensive-audit-system-in-nestjs-and-express-js-b34af8588f58) — Function-based and class-based middleware approaches, res.on('finish') pattern.
- **"TypeORM Subscribers for Audit Logging"** (https://medium.com/@thapasamresh9/subscribers-entity-listeners-in-typeorm-with-nestjs-for-audit-log-63b7813eb804) — Entity lifecycle events, nestjs-cls for request-scoped user context.
- **"Build an Audit Log System in Node.js"** (https://operational.co/usecases/build-an-audit-log-system-in-nodejs) — SDK-based approach using Operational's event ingestion API.
- **"Add audit logging to a Node Express app"** (https://learnwithjason.dev/blog/audit-logging-node-express) — WorkOS SDK integration tutorial.

### Database-Level Patterns
- **"How to Automatically Store Table History in PostgreSQL"** (https://www.codegenes.net/blog/how-to-store-table-history-in-postgresql/) — Trigger-based automatic history tables.
- **"Implementing System-Versioned Tables in Postgres"** (https://hypirion.com/musings/implementing-system-versioned-tables-in-postgres) — Snapshot + history table with tstzrange, GiST indexes, temporal queries.
- **"PostgreSQL Audit Trigger"** (https://wiki.postgresql.org/wiki/Audit_trigger) — Generic audit.logged_actions table with schema/table/user/operation/old/new data.

---

## Canonical Audit Event Shape (synthesized from research)

```typescript
interface AuditEvent {
  id: string;                          // unique event ID
  timestamp: string;                   // ISO 8601 UTC
  tenantId: string;                    // multi-tenant scoping
  actor: {
    id: string;
    type: 'user' | 'service' | 'system';
    email?: string;
    roles?: string[];
  };
  action: string;                      // verb e.g. "document.updated"
  resource: {
    type: string;                      // e.g. "document", "user"
    id: string;
  };
  context: {
    ipAddress?: string;
    userAgent?: string;
    requestId?: string;                // correlation ID
    sessionId?: string;
    source?: 'api' | 'ui' | 'webhook' | 'system';
  };
  changes?: {
    before: Record<string, unknown>;
    after: Record<string, unknown>;
  };
  result: 'success' | 'failure' | 'denied';
  metadata?: Record<string, unknown>;
  integrity?: {
    hash: string;                      // SHA-256 of event content
    previousHash?: string;             // hash chain for tamper detection
    algorithm: string;
  };
}
```

---

## Top Candidates for Deep Research

| Priority | Repo | Why |
|----------|------|-----|
| 1 | retracedhq/retraced | Full audit log service, TypeScript, enterprise-grade, embeddable UI, hash-chain immutability |
| 2 | logto-io/logto | Production auth platform with audit subsystem, multi-tenant, TypeScript |
| 3 | event-driven-io/emmett | Event sourcing framework showing audit-as-byproduct pattern, TypeScript-native |
| 4 | operational-co/operational.co | Self-hostable audit log SaaS, SDK-first approach |
| 5 | budibase/budibase | Production low-code platform with built-in audit logs, TypeScript |
| 6 | twentyhq/twenty | Large CRM with activity tracking, NestJS + Prisma architecture |
| 7 | medusajs/medusa | E-commerce with event bus architecture (auditable by design) |
| 8 | tomaslachmann/open-audit | Lightweight audit library with pluggable storage adapters |
