# Data Layer — PostgreSQL + Drizzle ORM — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Decision:** PostgreSQL + **Drizzle ORM** (code-first, SQL-in-TypeScript), integrated as Better Auth's database adapter.
**Depends on / relates to:**
- [Login spec](./2026-06-29-page-101-login-design.md) — Better Auth needs this data layer.
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — same Next.js 16 app.

---

## 1. Purpose & rationale

Standardize the persistence layer on **PostgreSQL** accessed through **Drizzle ORM**. Drizzle is chosen over Prisma because it is code-first and TypeScript-native (no codegen step), lean and edge-ready, and philosophically matched to Better Auth (both "live in your codebase"). Both are first-class Better Auth adapters, so this is a data-layer-character decision, not a compatibility one.

This spec defines the data layer **conventions and wiring** for the whole app. It does not define domain/business tables for individual screens — those arrive with each page spec (e.g. transactions, bills, goals). It does cover the **auth tables** Better Auth requires, since auth is the first consumer.

---

## 2. Stack & dependencies

- **PostgreSQL** (v16+).
- **Drizzle ORM** + **drizzle-kit** (migrations / schema tooling).
- **Postgres driver:** `postgres` (postgres.js) for the standard Node runtime. If we later deploy to a serverless Postgres (e.g. Neon), swap in its serverless/HTTP driver behind the same client module.
- **Better Auth** Drizzle adapter (`better-auth/adapters/drizzle`); consider `better-auth/minimal` to drop the bundled Kysely we don't need.

---

## 3. Project structure

```
db/
  index.ts          # the Drizzle client (singleton)
  schema/
    index.ts        # re-exports all tables
    auth.ts         # Better Auth tables (user, session, account, verification)
    <domain>.ts     # per-feature tables, added by page specs
  migrations/       # drizzle-kit generated SQL + journal
drizzle.config.ts   # drizzle-kit config (schema path, out dir, dialect, DATABASE_URL)
lib/
  auth.ts           # Better Auth server, wired to the Drizzle adapter
  env.ts            # validated env access (DATABASE_URL, AUTH_* ...)
```

**Principle:** one Drizzle client instance for the app; schema is the single source of truth; types are inferred (no generate step).

---

## 4. Database client

- `db/index.ts` exports a single Drizzle instance bound to a pooled `postgres` connection.
- Reuse a **module-level singleton** to avoid exhausting connections during dev HMR and in serverless (cache on `globalThis` in non-production).
- Connection string from **`DATABASE_URL`** (validated in `lib/env.ts`); never hardcoded, never committed (`.env` is secret per repo conventions).
- For serverless deployment, route through a pooler (PgBouncer / Neon pooled endpoint); the driver module is the single place that changes.

---

## 5. Better Auth integration

- `lib/auth.ts` constructs Better Auth with `drizzleAdapter(db, { provider: "pg", schema })`.
- Enable **`experimental.joins: true`** — the Drizzle adapter supports joins out of the box since Better Auth 1.4.0, reducing round-trips for session+user reads.
- **Auth schema** (`db/schema/auth.ts`) holds the Better Auth tables: `user`, `session`, `account`, `verification` (plus any plugin tables). Generate the initial schema with the **Better Auth CLI** (`@better-auth/cli generate`), commit it into `db/schema/auth.ts`, then manage changes through drizzle-kit migrations.
- Sessions are **database-backed** (per the Login spec) — the `session` table is the revocation point.

> Note: Better Auth's built-in `getMigrations` only works with its internal Kysely adapter. With the Drizzle adapter we use **drizzle-kit migrations** (§6) instead.

---

## 6. Schema conventions & migrations

**Conventions:**
- Table & column names: `snake_case` in the DB; Drizzle TS objects in `camelCase`.
- Primary keys: text/UUID ids (align with Better Auth's id strategy for auth tables; domain tables follow the same for consistency).
- Every domain table carries `created_at` / `updated_at` (`timestamptz`, default `now()`).
- Foreign keys explicit with appropriate `on delete` behavior.
- Money stored as **integer minor units** (cents) in a `bigint`/`integer` column — **never float, never `numeric`-as-decimal for arithmetic**. (Decision: minor units, settled here for all domains.) See §6.1 for the shared type.

### 6.1 Shared `Money` type (single source of truth)

`Money` is the one money contract used by every domain function and every widget (referenced across the dashboard specs). Defined once in `lib/money.ts`:

```ts
// lib/money.ts
export type Money = { amountMinor: number; currency: string } // e.g. { amountMinor: 24039900, currency: 'USD' }
export function formatMoney(m: Money): string  // "$240,399.00" — the single formatter used at every render edge
```

- DB stores `amountMinor` (integer minor units) + a currency where relevant; the app is single-currency (USD) initially but the type carries `currency` to avoid a later migration.
- All arithmetic happens on `amountMinor` (integers). Formatting happens only at the UI edge via `formatMoney`. No component formats money ad-hoc.

**Migration workflow:**
1. Edit schema files under `db/schema/`.
2. `drizzle-kit generate` → produces a versioned SQL migration in `db/migrations/`.
3. Review the SQL, commit it with the schema change.
4. `drizzle-kit migrate` applies migrations (run in deploy pipeline; `push` allowed only for local prototyping).

Migrations are committed artifacts and code-reviewed like any other change.

---

## 7. Usage patterns

- **Server-only:** the Drizzle client is imported only in server code (Server Components, route handlers, server actions). Never shipped to the client.
- Queries colocated with their feature (a `db`/`queries` module per domain) and typed via Drizzle's inference.
- Transactions via `db.transaction(...)` where multiple writes must be atomic.

---

## 8. Environment & secrets

- `DATABASE_URL` (required) — validated at startup via `lib/env.ts`; app fails fast if missing/invalid.
- Auth-related secrets (`AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, Better Auth secret) live alongside in env.
- All secrets in `.env` (untracked) per repo conventions; provide a committed `.env.example` listing keys without values.

---

## 9. Testing

- **Schema/migration check:** CI runs `drizzle-kit` to confirm schema and committed migrations are in sync (no drift).
- **Query/integration tests:** against a disposable Postgres (Docker / Testcontainers or an ephemeral CI database), seeding minimal fixtures. Deferred to the implementation plan but required before domain features ship.
- Unit tests that touch the DB use the test database, never a shared/real one.

---

## 10. Acceptance criteria

1. `db/index.ts` exposes a single pooled Drizzle client reading `DATABASE_URL`; safe under dev HMR / serverless (singleton).
2. `drizzle.config.ts` is configured for Postgres with schema path and migrations output.
3. Better Auth is wired to the Drizzle adapter with `experimental.joins: true`; `user`/`session`/`account`/`verification` tables exist in `db/schema/auth.ts` and have an initial committed migration.
4. `drizzle-kit generate` + `migrate` produce and apply migrations; migrations are committed.
5. `.env.example` lists `DATABASE_URL` and required `AUTH_*` keys; no secrets committed.
6. The Drizzle client is never imported into client-side bundles.
7. `npm run build` succeeds; CI schema-drift check passes.

---

## 11. Notes / deferred

- **Hosting:** local Docker Postgres for dev; production Postgres (managed/serverless) chosen at deploy time. Driver swap isolated to `db/index.ts`.
- **Domain tables** (transactions, bills, goals, accounts, and a categories reference for expense categories) are defined in their respective domain specs and added under `db/schema/` with their own migrations.
- **Not tables — derived query modules:** `statistics` (e.g. weekly comparison) and the expense-category **breakdown/aggregation** are computed *over the transactions table*, not stored as their own tables. They live as query functions in the relevant domain's DAL. No phantom `statistics` schema.
- **Edge:** if edge session verification is later needed, add Better Auth's JWT/cookie-cache layer — independent of this ORM choice.
