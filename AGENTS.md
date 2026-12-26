# Omnichannel Monorepo Agent Context Router (`@tupynambalucas-dev/omnichannel`)

Layer-1 root context router for `tupynambalucas-dev/omnichannel`, an enterprise multi-tenant omnichannel messaging gateway, polymorphic UI compiler, and deterministic JSONB FSM workflow engine for WhatsApp Cloud API and Instagram Messaging API.

## Verification Commands (Commands-First)

```bash
pnpm typecheck
pnpm test
pnpm lint
pnpm build
```

## Architectural Boundaries & Ubiquitous Language

- **Webhook Edge Ingestion (`POST /webhooks/meta`)**: Captures raw UTF-8 bytes on `request.rawBody`, verifies `X-Hub-Signature-256` via constant-time `crypto.timingSafeEqual`, filters Instagram `is_echo` and WhatsApp `statuses`, and normalizes events into `CanonicalInboundEnvelope`.
- **Two-Layer Deduplication & FIFO Ordering**: Claims 24-hour Redis keys (`dedup:msg:{channel}:{providerMessageId}`, `EX 86400 NX`), dispatches to BullMQ (`omnichannel-inbound-events`), and enforces per-conversation mutex locking (`lock:conv:{conversationKey}`) with `250ms` delayed rescheduling.
- **Deterministic FSM Execution**: Rehydrates `ConversationSession` from State Redis / Cloud PostgreSQL (scoped via `app.current_tenant_id` RLS), evaluates global opt-out/reset/handoff keywords, executes deterministic nodes, and checkpoints state before outbound HTTP calls.
- **Polymorphic Compilation & Rate-Limited Delivery**: Compiles channel-neutral UI blocks (`TEXT`, `QUICK_CHOICES`, `MENU_CHOICES`, `CTA_URL`, `CAROUSEL_CARDS`) into WhatsApp or Instagram payloads, resolves tokens via `process.env[accessTokenSecretRef]`, pauses on rate limits (`130429`, `131056`, HTTP `429`), and halts permanently on `131026`, `131047`, or Instagram subcode `2534022`.

## Bounded Context Navigation

| Layer | Structural Unit                 | Context Router                                   | Documentation                                    | Responsibility                                                                                         |
| :---: | :------------------------------ | :----------------------------------------------- | :----------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| **1** | **Monorepo Root (`.`)**         | [`AGENTS.md`](./AGENTS.md)                       | [`README.md`](./README.md)                       | Turborepo task graph, strict pnpm catalogs, ESLint boundary rules, Solution-Style TSConfig.            |
| **2** | **Core (`core/`)**              | [`core/AGENTS.md`](./core/AGENTS.md)             | [`core/README.md`](./core/README.md)             | `@tupynambalucas-dev/omnichannel-core`: zero-I/O Zod v4 contracts, validators, and FSM schemas.        |
| **2** | **API (`api/`)**                | [`api/AGENTS.md`](./api/AGENTS.md)               | [`api/README.md`](./api/README.md)               | `@tupynambalucas-dev/omnichannel-api`: Fastify v5 gateway, compiler, BullMQ workers, PostgreSQL RLS.   |
| **2** | **References (`references/`)**  | [`references/AGENTS.md`](./references/AGENTS.md) | [`references/README.md`](./references/README.md) | Diataxis engineering documentation hub (`tutorials/`, `how-to-guides/`, `reference/`, `explanation/`). |
| **2** | **Agent Bindings (`.agents/`)** | [`.agents/AGENTS.md`](./.agents/AGENTS.md)       | [`.agents/README.md`](./.agents/README.md)       | Agent Mesh plugin bindings (`plugins.json`) and local plans workspace.                                 |

## Operational & Security Guardrails

- **Strict Package Boundaries**: `core` has zero infrastructure coupling (enforced by `no-restricted-imports` and `no-restricted-properties` in [`eslint.config.ts`](./eslint.config.ts)); `api` imports `core` strictly through `@tupynambalucas-dev/omnichannel-core`.
- **Cloud-First Persistence with Zero-Config Fallback**: Production uses Cloud PostgreSQL (`FORCE ROW LEVEL SECURITY`) and dual TLS Redis (`REDIS_QUEUE_URL` with `noeviction`; `REDIS_STATE_URL` with `volatile-ttl`). Blank datastore URLs in development activate deterministic in-memory fallbacks.
- **Secret Reference Resolution**: Never store plaintext tokens in PostgreSQL; `tenant_channels.access_token_secret_ref` stores only the environment variable name.

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.
- `.agents/plans/` is ignored in `.gitignore` and un-ignored in `.ignore` and `.rgignore`.

## Required Skills

- **Atelier**: `router-architect`, `plan-architect`.
- **GitHub & Repo**: `pnpm-workspace-architect`, `readme-architect`, `readme-auditor`, `github-repo-architect`, `github-flow-operator`.
- **Docs & Secrets**: `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`, `infisical-vault-operator`.
