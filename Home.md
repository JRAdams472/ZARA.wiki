# Zara

Zara is an enterprise multi-tenant **mortgage fee engine**: a
Node.js/TypeScript management plane (JDM rule editor, RBAC gatekeeper,
`DEV→QA→UAT→PROD` rule promotion) driving a stateless Rust `zen-engine`
execution service that returns TRID-categorized fee payloads in under
15 ms — over a shared PostgreSQL cluster with schema-per-environment
isolation and row-level tenant security.

## Pages

- [[Management Console|Management-Console]] — the Z5 web console: auth
  model, env gating, JDM rule editor, promotion pipeline, tenant admin.

## Architecture

| Plane | Technology | Surface |
|---|---|---|
| Execution engine | Rust, axum, `zen-engine`/`zen-expression` v2 | `:8400` |
| Management plane | Node.js/TypeScript, Fastify + postgres.js | `:8401` |
| Web console | Next.js 15 App Router + MUI (BFF pattern) | `:3400` |
| Data | PostgreSQL — schema-per-env + RLS on `tenant_id` | `:5532` |
| Identity | JWT via OIDC (Dex dev / enterprise IdP prod) | — |
| Secrets | OpenBao transit, AES-256-GCM envelopes | `:8200` |

Security posture is deny-first throughout: asymmetric JWT validation,
tenant/environment claims from verified tokens only, immutable
published artifacts, append-only hash-chained audit, no PII across the
engine boundary, secrets never in the repository.

## Source docs

Authoritative documentation lives in the repo: `docs/megaplan-mpe-113.md`,
`docs/adr/`, `docs/data-plane.md`, `docs/engine.md`, `docs/mgmt.md`,
`docs/web.md`, `docs/fee-model.md`.
