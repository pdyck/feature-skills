# Survey: Audit Logs

## Research Brief
- **Feature:** Full audit log system — capture, storage, querying, retention, compliance
- **Language filter:** TypeScript/JavaScript (also accepting Go repos with excellent audit log architecture)
- **Starting points:** None — discovered from scratch
- **Specific concerns:** Multi-tenant SaaS patterns, developer experience
- **Constraints:** None

## Search Queries Executed
- `Web search: "audit log typescript open source"` — found Retraced, open-audit, express-audit-logger
- `Web search: "audit trail npm packages"` — found 20+ npm packages, most unmaintained
- `Web search: "open source SaaS audit log"` — found Retraced/BoxyHQ, Logto, Directus, Infisical, Strapi
- `Web search: "createAuditLog typescript site:github.com"` — found Infisical, Prisma examples
- `Web search: "AuditLog interface typescript site:github.com"` — found various implementations
- `Web search: "audit middleware express nestjs site:github.com"` — found express-audit-logger, nestjs-audit
- `Web search: "audit log schema prisma drizzle typeorm site:github.com"` — found bemi-prisma, typeorm-auditing, prisma-audit
- `Web search: "event sourcing audit typescript"` — found emmett, EventStoreDB, zitadel
- `Web search: "mongoose plugin audit site:github.com"` — found mongoose-audit-log, mongoose-audit-trail, mongoose-footprints
- `Web search: "immutable audit append-only log typescript"` — found hash-chained patterns, OTel pipeline
- `Web search: "BoxyHQ audit logs retraced"` — detailed Retraced architecture
- `Web search: "WorkOS audit log API"` — WorkOS event model (actor/action/target/context)
- `Web search: "Bemi audit trail prisma"` — CDC-based approach with PG triggers

## Candidates (with classification)

### Dedicated Audit Log Services
1. retracedhq/retraced — Standalone TypeScript audit log service, PG + Elasticsearch + NSQ, multi-tenant, embeddable viewer. 432 stars.
2. auditumio/auditum — Cloud-native Go audit log service with gRPC + HTTP, Protobuf schema. 62 stars.
3. nearform/trail — Node.js audit trail service, PostgreSQL (ARCHIVED). Was well-designed.
4. stefanwalther/audit-log-service — MongoDB audit log microservice, Node.js. 208 commits.
5. vechr/audit-service — NestJS-based audit trail microservice using NATS + Prisma (archived).

### Open Source SaaS Platforms (with embedded audit logs)
6. directus/directus — Data platform with activity + revision dual-table pattern. 30k+ stars.
7. logto-io/logto — Auth platform with embedded tenant-scoped audit log. 11.6k stars.
8. Infisical/infisical — Secrets platform with embedded audit log + streaming + retention. 24.9k stars.
9. strapi/strapi — Headless CMS with lifecycle hook-based audit (enterprise). 67k+ stars.
10. ToolJet/ToolJet — Low-code platform with embedded audit logs. 35k+ stars.
11. getlago/lago — Billing platform with tiered audit retention (Go/Ruby). 9.3k stars.
12. formbricks/formbricks — Survey platform with structured stdout audit events. TypeScript.
13. zitadel/zitadel — Event-sourced identity platform, audit trail IS the system (Go). 12.9k stars.
14. boxyhq/saas-starter-kit — SaaS starter integrating Retraced for audit. 4,700 stars.
15. twenty — CRM with audit logs. 40k stars.

### ORM Plugins / Extensions
16. BemiHQ/bemi-prisma — CDC via PG triggers + app context injection via Prisma middleware. 110 stars.
17. kibae/typeorm-auditing — Decorator-based auto history tables for TypeORM. 30 stars.
18. nielsgl/sequelize-paper-trail — Sequelize model versioning / audit trail.
19. sourcefuse/loopback4-audit-log — LoopBack 4 audit extension, multi-DB. 36 stars.
20. ccanow/mongoose-audit-log — Mongoose plugin for entity change tracking.
21. quile8x/mongoose-audit-trail — Mongoose plugin with JSON diff storage.
22. prisma/prisma-client-extensions (audit-log-context) — Official Prisma audit example.
23. @explita/prisma-audit-log — Prisma extension with field-level tracking and masking.

### Framework Decorators / Middleware
24. appstellar-team/nestjs-audit — NestJS @Audit() decorator with Console/Mongoose/SNS transports. 22 stars.
25. horlabyc/express-audit-logger — Express middleware with pluggable storage, masking, path exclusions.
26. thanhlcm90/nestjs-auditlog — NestJS SDK with multiple exporters including ClickHouse.
27. leomibking/nestjs-typeorm-auditing — NestJS + TypeORM + CLS for user context in subscribers.

### Lightweight Libraries
28. tomaslachmann/open-audit — Pluggable storage adapters (PG, MySQL, SQLite, Mongo, File). TypeScript.
29. @sap/audit-logging — Enterprise audit logging for Node.js (SAP ecosystem).

### Event Sourcing
30. event-driven-io/emmett — TypeScript event sourcing framework (PG/Mongo/SQLite).

## Clusters Identified

### Cluster A: Dedicated Audit Log Service
**Repos:** retracedhq/retraced, auditumio/auditum, nearform/trail, vechr/audit-service
**Core idea:** Audit log as a separate microservice that receives events via API, stores durably, provides search/export/viewer UI. App sends structured events explicitly. Strongest separation of concerns, supports cross-service aggregation. Requires separate deployment.

### Cluster B: Embedded Dual-Table (Activity + Revision)
**Repos:** directus/directus, logto-io/logto, Infisical/infisical, ToolJet/ToolJet, getlago/lago
**Core idea:** Audit tables embedded in the app's database. Often split into activity table (who/what/when) and revision table (before/after snapshots + deltas). Simplest deployment, lowest latency, but tightly coupled to the app.

### Cluster C: ORM Plugin / Middleware Interception
**Repos:** BemiHQ/bemi-prisma, kibae/typeorm-auditing, mongoose-audit-log, sequelize-paper-trail, prisma-client-extensions
**Core idea:** Intercept at the ORM query layer to automatically capture changes. Near-zero manual instrumentation. Misses raw SQL and non-ORM paths. User context injection is the key challenge (solved via CLS or middleware).

### Cluster D: Event Sourcing as Audit
**Repos:** zitadel/zitadel, event-driven-io/emmett
**Core idea:** The event store IS the audit trail. All state changes are immutable events with aggregate type/id, event type, and sequence numbers. Audit comes for free but requires building the system around event sourcing.

### Cluster E: Framework Decorator / Interceptor
**Repos:** appstellar-team/nestjs-audit, express-audit-logger, nestjs-typeorm-auditing
**Core idea:** Declarative audit capture via framework-level decorators (@Audit) or middleware. Per-route control, DX-focused. Framework-specific but shows good API patterns.

### Cluster F: Database-Level CDC / Triggers
**Repos:** BemiHQ/bemi-prisma (CDC side), pgaudit
**Core idea:** Capture changes at the PostgreSQL WAL/trigger level. 100% reliable — catches raw SQL, background jobs, everything. App injects context (user, endpoint) into DB session variables. Requires Postgres.

### Cluster G: Structured Stdout / External Pipeline
**Repos:** formbricks/formbricks, OpenTelemetry pipeline pattern
**Core idea:** App emits structured JSON events to stdout or OTel collector. External systems (ELK, Splunk, S3) handle storage and search. Zero storage coupling. Requires external infrastructure.

## Selected for Deep Dive

1. **retracedhq/retraced** (Cluster A) — Most complete open-source audit log service, 97.6% TypeScript, multi-tenant, embeddable viewer, production-grade
2. **directus/directus** (Cluster B) — Best-documented dual-table (activity + revision) pattern, 30k+ stars, multi-DB support
3. **Infisical/infisical** (Cluster B) — Multi-tenant embedded audit with retention policies, streaming, 24.9k stars
4. **BemiHQ/bemi-prisma** (Cluster C/F) — Unique hybrid: ORM middleware for context + database CDC for capture. Novel approach
5. **zitadel/zitadel** (Cluster D) — Gold standard event-sourced audit trail, immutable by design, 12.9k stars (Go but arch transferable)
6. **kibae/typeorm-auditing** (Cluster C) — Clean decorator/subscriber ORM plugin pattern, TypeScript
7. **appstellar-team/nestjs-audit** (Cluster E) — Clean decorator-based framework pattern with pluggable transports
