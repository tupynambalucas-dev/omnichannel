<context-hierarchy>
  <parent src="../AGENTS.md" type="global-rules" />
</context-hierarchy>

# Omnichannel Reference Hub Agent Context Router (`omnichannel/references`)

Layer-2 context router for the Diataxis engineering documentation hub (`references/`) of `@tupynambalucas-dev/omnichannel`.

## Verification Commands (Commands-First)

```bash
pnpm --filter @tupynambalucas-dev/omnichannel-api test
pnpm typecheck
pnpm build
```

## Architectural Boundaries & Ubiquitous Language

- **Strict Diataxis Quadrants**: Classify every document into exactly one quadrant (`tutorials/`, `how-to-guides/`, `reference/`, `explanation/`) before authoring; never mix step-by-step instructions into `reference/` or `explanation/`.
- **Code-First Verification**: Derive all identifiers, environment variable names, SQL DDL, queue names, TTL constants, and Zod schemas directly from [`../core/src/`](../core/src/) and [`../api/src/`](../api/src/).
- **Schema-Validated Examples**: Every workflow JSON example in `reference/declarative-fsm-workflow-schema.md` MUST pass `WorkflowDefinitionSchema.parse()` via `api/test/documentation-alignment.test.ts`.
- **Index Synchronization**: Register every new or renamed document in [`README.md`](./README.md) and verify all relative links resolve on disk.

## Navigation Table

| Layer | Structural Unit                      | Context Router                 | Documentation                        | Responsibility                                                 |
| :---: | :----------------------------------- | :----------------------------- | :----------------------------------- | :------------------------------------------------------------- |
| **1** | **Monorepo Root (`../`)**            | [`../AGENTS.md`](../AGENTS.md) | [`../README.md`](../README.md)       | Workspace orchestration and global governance.                 |
| **2** | **Reference Hub (`.`)**              | [`AGENTS.md`](./AGENTS.md)     | [`README.md`](./README.md)           | Master Diataxis index and quadrant navigation matrix.          |
| **-** | **Tutorials (`tutorials/`)**         | —                              | [`tutorials/`](./tutorials/)         | Learning-oriented end-to-end onboarding lessons.               |
| **-** | **How-To Guides (`how-to-guides/`)** | —                              | [`how-to-guides/`](./how-to-guides/) | Task-oriented operational runbooks for practitioners.          |
| **-** | **Reference (`reference/`)**         | —                              | [`reference/`](./reference/)         | Information-oriented HTTP, SQL, env, queue, and FSM specs.     |
| **-** | **Explanation (`explanation/`)**     | —                              | [`explanation/`](./explanation/)     | Understanding-oriented architectural rationale and trade-offs. |

## Operational & Security Guardrails

- **Anti-Proliferation Invariant**: Quadrant subdirectories (`tutorials/`, `how-to-guides/`, `reference/`, `explanation/`) are leaf content folders and MUST NEVER contain child `AGENTS.md` or boilerplate `README.md` files.
- **Source Attribution**: Cite canonical upstream URLs and specification versions at the bottom of each document.
- **Secret Hygiene**: Never include real access tokens, webhook secrets, or connection credentials in examples; use `<YOUR_VARIABLE_NAME>` placeholders and `accessTokenSecretRef`.
- **Zero-Emoji & Language Policy**: Author all documentation strictly in `en-US` with zero emojis.

## Architectural Plans & Dual-Storage Matrix

- Plans reside under `../.agents/plans/{pending,backlog,completed,superseded}/<slug>/` in `pt-BR` and stay mirrored in `<appDataDir>/brain/<conversation-id>/<slug>/`.

## Required Skills

- `docusaurus-architect`, `docusaurus-mdx-architect`, `docusaurus-auditor`, `documentation-researcher`, `readme-architect`, `router-architect`.
