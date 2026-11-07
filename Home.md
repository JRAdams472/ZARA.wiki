# Zara

Zara is an enterprise multi-tenant **mortgage fee engine**: a
Node.js/TypeScript management plane (JDM rule editor, RBAC gatekeeper,
`DEV→QA→UAT→PROD` rule promotion) driving a stateless Rust `zen-engine`
execution service that returns TRID-categorized fee payloads in under
15 ms — over a shared PostgreSQL cluster with schema-per-environment
isolation and row-level tenant security.

**Status: MVP complete.** The Z6 validation + hardening milestone
proved the full pipeline end-to-end — two tenants isolated at the UI,
API, and database layers; a JDM graph promoted `DEV→QA→UAT→PROD` with
SHA-256 continuity; a live TRID eval against the seeded fee matrix
inside the 15 ms budget; and the deep hardening gate (OWASP + STRIDE +
ADR drift) passed with zero critical findings open.

## Pages

- [[Management Console|Management-Console]] — the web console: auth
  model, env gating, Simple | Advanced JDM rule editing, promotion
  pipeline, tenant admin — with zarashots-captured screenshots.

## Architecture

| Plane | Technology | Surface |
|---|---|---|
| Execution engine | Rust, axum, `zen-engine`/`zen-expression` v2 | `:8400` |
| Management plane | Node.js/TypeScript, Fastify + postgres.js | `:8401` |
| Web console | Next.js 15 App Router + MUI (BFF pattern) | `:3400` |
| Data | PostgreSQL — schema-per-env + RLS on `tenant_id` | `:5532` |
| Identity | JWT via OIDC (Dex dev / enterprise IdP prod) | — |
| Secrets | OpenBao transit, AES-256-GCM envelopes | `:8200` |
| Control channel | gRPC `EngineControl` — publish push + cache hot-reload | `:9443` |

Security posture is deny-first throughout: asymmetric JWT validation,
tenant/environment claims from verified tokens only, immutable
published artifacts, append-only hash-chained audit, no PII across the
engine boundary, secrets never in the repository.

## Source docs

Authoritative documentation lives in the repo:
`docs/megaplan-mpe-113.md`, `docs/adr/`, `docs/data-plane.md`,
`docs/engine.md`, `docs/mgmt.md`, `docs/web.md`, `docs/fee-model.md`,
`docs/security.md`, `docs/openbao-prod-runbook.md`,
`docs/wiki-screenshots.md`.
