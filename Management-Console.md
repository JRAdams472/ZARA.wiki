# Management Console

The web console on `:3400` is the only browser-facing surface — a thin
Next.js App Router client over the management API (`:8401`). The web
never touches Postgres or the engine, and access tokens never reach
browser JavaScript.

All screenshots below use **synthetic demo data only** (ACME Mortgage
demo tenant, `*@zara.dev` dev personas — no real or realistic PII).
Fresh shots are produced by the isolated `zarashots` stack
(`docs/wiki-screenshots.md`).

## Auth model

Dex auth-code + PKCE → sealed JWE httpOnly session cookie → `/bff`
proxy attaches the bearer server-side. In dev the BFF re-mints a
short-lived `zara-devtoken` per request (RS256, shared `.devkeys`
contract); in prod the real IdP injects tenant/env claims natively and
the dev seam stays unset.

Environment access is `claims ∩ role scope` resolved by mgmt —
unpermitted envs lock in the nav and redirect to the first effective
env; mgmt 403s regardless.

## Rules

`/{env}/rules` lists the environment's artifacts — drafts editable in
DEV only, published rows immutable, SHA-256 fingerprints on every
published row:

![DEV rules list — drafts + immutable published rows](images/rules-dev.png)

## Rule editor — Simple | Advanced

`/{env}/rules/{key}` embeds the GoRules `@gorules/jdm-editor`
(client-only, `ssr: false`). A **Simple | Advanced** toggle selects
the authoring surface:

- **Simple** — a standalone business-mode `DecisionTable` bound to the
  graph's single `decisionTableNode`, with guided input pickers
  (`loan.*`/`borrower.*`/`property.*` catalog) and a fee-output schema
  (`charged`, `amount`, `feeCode`, `tridBucket`, `op`, `value`).
  Table edits patch only the node's `content` — ids, positions, and
  edges are preserved.
- **Advanced** — the full JDM node graph. Rules with zero or multiple
  table nodes get an explanatory notice and stay on Advanced.

Working-copy model: drafts are mutable DEV working copies; published
rows are immutable revisions; detail prefers the draft when both
exist. Save draft / Publish / Delete draft / New draft from published
— DEV + write role only; publish surfaces the returned full sha256;
mgmt errors render verbatim.

![Simple mode — business DecisionTable on a DEV draft](images/rules-dev-detail.png)

## Promotion pipeline

Published rows carry a Promote affordance whose target is derived
(`dev→qa→uat→prod` — skipping is inexpressible) and role-gated to
match `canPromote`: **engineer** promotes ≤UAT, **release manager**
through PROD sign-off, **auditor** never. The confirm dialog shows
the graph sha256; the result reports the `published` engine-push flag
(`false` → the snapshot poller converges, per ADR-0004).

![Promote confirm — DEV → QA with full sha256](images/p3-promote-confirm.png)

![Promoted — sha256 + engine-publish flag](images/p3-promoted-snackbar.png)

Promotion history per env is append-only — every row attributes the
actor and the graph sha:

![PROD promotion history](images/promotions-prod.png)

### The same screen, two roles

Engineer on UAT — published rows, no promote affordance (PROD sign-off
is RM-only, enforced server-side too):

![Engineer on UAT — zero Promote-to-PROD](images/p3-engineer-uat-nopromote.png)

Release manager on UAT — `Promote to PROD` on every published row,
admin nav unlocked:

![RM on UAT — Promote to PROD + admin nav](images/p3-rm-uat-prod-promote.png)

Auditor — read-only everywhere, zero mutation affordances:

![Auditor read-only](images/p2-auditor-readonly.png)

## Tenant admin (Release Manager only)

`/admin/grants` — list/create/revoke role grants for the tenant; the
server's last-release-manager refusal renders verbatim:

![Role grants admin](images/admin-grants.png)

`/admin/audit` — control-plane event tail with the hash-chain verify
verdict on top:

![Audit trail — chain verified](images/admin-audit.png)

Admin nav is hidden for non-RM roles; direct `/admin/*` access renders
an explicit restriction — and mgmt 403s the underlying calls either
way.

## Testing

- **Vitest** — component + gate coverage (`npm test`).
- **Playwright e2e** (`web/e2e/`, MPEx convention) — per-persona dex
  storage states (incl. a Northstar `ns-engineer` persona); engineer
  DEV→QA→UAT promote flow, auditor read-only assertions, RM PROD
  sign-off + admin screens, two-tenant isolation (each persona's view
  checked from the other's tenant), a UI-driven DEV→PROD lifecycle
  spec with SHA-256 continuity assertions, and Simple-mode editing.
  A global teardown sweeps `e2e.*` drafts for both tenants. Runs
  against the seeded stack locally and in the CI `e2e` job (postgres +
  openbao + dex + mgmt + web provisioned per run).
