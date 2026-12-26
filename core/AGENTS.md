<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Omnichannel Core Agent Context Router (`@tupynambalucas-dev/omnichannel-core`)

Layer-2 context router for `@tupynambalucas-dev/omnichannel-core`, the pure, runtime-agnostic TypeScript contract library housing Zod v4 schemas, channel limits, UUIDv7 generators, input validators, and Finite State Machine (FSM) workflow definitions.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tupynambalucas-dev/omnichannel-core typecheck
pnpm --filter @tupynambalucas-dev/omnichannel-core lint
pnpm --filter @tupynambalucas-dev/omnichannel-core build
```

## Architectural Boundaries & Ubiquitous Language

- **Contract Layer (`src/schemas/`, `src/constants.ts`)**: Defines `.strict()` Zod v4 objects and discriminated unions (`CanonicalInboundEnvelopeSchema`, `AbstractUiComponentSchema`, `WorkflowDefinitionSchema`, `ConversationSessionSchema`, `TenantRecordSchema`) re-exported from [`src/index.ts`](./src/index.ts).
- **Graph Integrity Refinement**: `WorkflowDefinitionSchema` enforces at parse time that all `node.id` values are unique and that `entryNodeId` exists in `nodes`.
- **Declarative Workflow Builders (`src/workflows/`)**: Typed builders (`enterprise-standard-onboarding`, `enterprise-guided-prototype`) invoke `WorkflowDefinitionSchema.parse()` before returning so invalid lengths or broken references fail immediately.
- **Pure Utilities (`src/utils/`)**: Provides RFC 9562 time-ordered UUIDv7 generation (`generateUuidV7`) and deterministic conversational validators (`CPF` Modulo-11, `EMAIL`, `PHONE_E164`, `NUMERIC`, `REGEX`, `TEXT`).

## Navigation Table

| Layer | Structural Unit                      | Context Router                                       | Documentation                                        | Responsibility                                                      |
| :---: | :----------------------------------- | :--------------------------------------------------- | :--------------------------------------------------- | :------------------------------------------------------------------ |
| **1** | **Monorepo Root (`../`)**            | [`../AGENTS.md`](../AGENTS.md)                       | [`../README.md`](../README.md)                       | Workspace orchestration, catalogs, and global pipeline scripts.     |
| **2** | **Core Package (`.`)**               | [`AGENTS.md`](./AGENTS.md)                           | [`README.md`](./README.md)                           | Exported contracts catalog, workflow catalog, and build commands.   |
| **2** | **API Service (`../api/`)**          | [`../api/AGENTS.md`](../api/AGENTS.md)               | [`../api/README.md`](../api/README.md)               | Fastify v5 consumer implementing runtime webhook and FSM execution. |
| **2** | **Reference Hub (`../references/`)** | [`../references/AGENTS.md`](../references/AGENTS.md) | [`../references/README.md`](../references/README.md) | Declarative FSM workflow schema and wire format specifications.     |

## Operational & Security Guardrails

- **Zero Infrastructure Coupling**: `core` MUST NEVER import `fastify`, `@fastify/*`, `pg`, `ioredis`, `bullmq`, `mongoose`, `@sentry/*`, `pino*`, or access `process.env`. Only `zod` and built-in `node:crypto` are permitted (enforced in [`../eslint.config.ts`](../eslint.config.ts)).
- **Strict ESLint Boundary Rules**: Every function in `core/**/*.ts` MUST declare explicit parameter types, explicit return types, and explicit boolean expressions.
- **Zod v4 Idioms**: Use top-level formats (`z.uuid()`, `z.url()`, `z.iso.datetime()`), two-argument `z.record(z.string(), valueSchema)`, `.strict()`, and `z.discriminatedUnion`.
- **Workflow Authoring Invariants**: Bind `ASK_INTERACTIVE` transitions strictly to immutable `payloadId` strings (never visual titles), enforce `WHATSAPP_LIMITS` (`MAX_BUTTON_TITLE_LENGTH = 20`, `MAX_LIST_ROW_TITLE_LENGTH = 24`, `MAX_LIST_ROW_DESCRIPTION_LENGTH = 72`, `MAX_HEADER_TEXT_LENGTH = 60`, `MAX_FOOTER_TEXT_LENGTH = 60`), and never create child `AGENTS.md` or `README.md` inside `src/`.

## Required Skills

- `pnpm-workspace-architect`, `documentation-researcher`, `readme-architect`, `router-architect`.
