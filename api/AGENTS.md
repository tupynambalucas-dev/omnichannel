<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Omnichannel API Agent Context Router (`@tupynambalucas-dev/omnichannel-api`)

Layer-2 context router for `@tupynambalucas-dev/omnichannel-api`, the stateless Fastify v5 HTTP gateway, polymorphic Meta Graph channel compiler, deterministic FSM workflow engine, and BullMQ worker runtime.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tupynambalucas-dev/omnichannel-api typecheck
pnpm --filter @tupynambalucas-dev/omnichannel-api test
pnpm --filter @tupynambalucas-dev/omnichannel-api lint
pnpm --filter @tupynambalucas-dev/omnichannel-api build
```

## Architectural Boundaries & Ubiquitous Language

- **Plugin Bootstrap (`src/plugins/registryPlugin.ts`)**: Registers `@fastify/env`, Zod validator/serializer compilers, Sentry, Helmet, CORS, rate-limiting (`600` req/min), Prometheus `/metrics`, PostgreSQL pool, State Redis, optional MongoDB archive, BullMQ workers, default tenant bootstrap (`tupynamba-lucas-enterprise`), `/health`, `/webhooks/meta`, and `/api/v1/tenants`.
- **Webhook Ingestion (`src/domains/webhooks/`)**: Captures `request.rawBody` inside the encapsulated `/webhooks` scope, verifies `X-Hub-Signature-256`, normalizes payloads into `CanonicalInboundEnvelope` (`wa:{phoneNumberId}:{fromWaId}` or `ig:{recipientId}:{senderId}`), claims `dedup:msg:{channel}:{providerMessageId}` (`EX 86400 NX`), and enqueues to `omnichannel-inbound-events`.
- **FIFO Worker & FSM Execution (`src/queues/inbound-webhook.worker.ts`, `src/domains/workflow/`)**: Acquires `lock:conv:{conversationKey}` (`EX 30 NX`), reschedules contended jobs by `250ms` via `job.moveToDelayed()`, evaluates 24-hour windows and global keywords, checkpoints before `HTTP_REQUEST`, and enqueues outbound UI components.
- **Outbound Delivery (`src/domains/compiler/`, `src/queues/outbound-dispatch.worker.ts`)**: Resolves tenant channel tokens from `process.env[accessTokenSecretRef]`, compiles abstract UI blocks into native Meta Graph payloads, pauses on rate limits (`130429`, `131056`, HTTP `429`), and throws `UnrecoverableError` on permanent policy/window errors (`131026`, `131047`, Instagram `10`/`2534022`).

## Navigation Table

| Layer | Structural Unit                   | Context Router                           | Documentation                                                                | Responsibility                                                    |
| :---: | :-------------------------------- | :--------------------------------------- | :--------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| **1** | **Monorepo Root (`../`)**         | [`../AGENTS.md`](../AGENTS.md)           | [`../README.md`](../README.md)                                               | Workspace orchestration, catalogs, and global pipeline scripts.   |
| **2** | **API Service (`.`)**             | [`AGENTS.md`](./AGENTS.md)               | [`README.md`](./README.md)                                                   | Fastify v5 gateway, endpoints, env config, and test runbook.      |
| **2** | **Core Contracts (`../core/`)**   | [`../core/AGENTS.md`](../core/AGENTS.md) | [`../core/README.md`](../core/README.md)                                     | Shared zero-I/O Zod v4 schemas, constants, and FSM definitions.   |
| **-** | **SQL Migration (`migrations/`)** | —                                        | [`migrations/0001_initial_schema.sql`](./migrations/0001_initial_schema.sql) | Authoritative PostgreSQL 16+ DDL with `FORCE ROW LEVEL SECURITY`. |

## Operational & Security Guardrails

- **Webhook Latency Budget (`< 50ms`)**: `/webhooks/meta` MUST NEVER call external HTTP APIs or execute multi-step workflows synchronously when `REDIS_QUEUE_URL` is configured; verify HMAC, deduplicate, enqueue, and return `200 OK`.
- **Encapsulated Raw Body Parser**: Keep `{ parseAs: 'buffer' }` encapsulated inside `webhook.routes.ts` so standard JSON parsing on `/api/v1/*` remains unaffected.
- **Tenant Isolation**: Every tenant-scoped PostgreSQL query MUST execute through `withTenantContext(pool, tenantId, fn)` so `app.current_tenant_id` enforces Row-Level Security.
- **Secret Reference Resolution**: Never persist plaintext Meta tokens in PostgreSQL; store only `access_token_secret_ref` and resolve from `process.env` at dispatch time.
- **Package Boundary & Testing**: Import shared contracts exclusively from `@tupynambalucas-dev/omnichannel-core` (deep `../core/src/*` imports are forbidden). Keep `test/` deterministic with in-memory fallbacks and never create child `AGENTS.md` or `README.md` inside `src/` or `test/`.

## Required Skills

- `pnpm-workspace-architect`, `documentation-researcher`, `infisical-vault-operator`, `readme-architect`, `router-architect`.
