# Domain — Transactions (+ derived Statistics & Expense Breakdown) — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Type:** Backend / domain spec — defines the `transaction` table + a `category` reference + the DAL functions and derived query modules consumed by the screens.
**Depends on:**
- [Data Layer spec](./2026-06-29-data-layer-orm-design.md) — Drizzle/Postgres, `Money` (§6.1), migrations, conventions.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL (server-only, auth+ownership), no client fetching.
**Consumed by:** Overview (104), Account Details (106), Transactions (107), Expenses (109) — and indirectly the Goals saving-summary (110, separate goals spec).

> This domain is the canonical owner of the `Transaction` entity (first defined in Transactions spec 107 §4). It also hosts the **derived** query modules `statistics` and the expense-category **breakdown** — these are computed over the `transaction` table and have **no tables of their own**.

---

## 1. Purpose

Persist the user's financial transactions (the ledger) and expose read APIs for: recent previews, the full filterable/paginated list, per-account history, period-comparison statistics, and category breakdowns. The ledger is **read-only from the UI** (no create/edit/delete in any spec'd screen); transaction ingestion/seeding is out of scope (§9).

---

## 2. Schema (Drizzle / Postgres)

### 2.1 `category` (reference table)
Small reference set for expense/income categories (Housing, Food, Transportation, Entertainment, Shopping, Others, …).

| Column | Type | Notes |
|--------|------|-------|
| `id` | text PK | |
| `key` | text unique | stable slug (e.g. `housing`) |
| `label` | text | display name |
| `icon` | text | icon identifier (maps to an `Icon`) |

Global reference (seeded), not per-user. Referenced by `transaction.category_id` and by category goals (goals domain).

### 2.2 `transaction` (ledger)

| Column | Type | Notes |
|--------|------|-------|
| `id` | text PK | |
| `user_id` | text FK → `user.id` | **indexed**; every query scopes by this |
| `account_id` | text FK → `bank_account.id` | nullable? **no** — a transaction belongs to an account; indexed for `getByAccount` |
| `category_id` | text FK → `category.id` | nullable for uncategorized |
| `name` | text | item/title (e.g. "GTR 5") |
| `shop_name` | text | merchant/shop (e.g. "Gadget & Gear") — **canonical field name `shopName`** (not `merchant`) |
| `payment_method` | text/enum | `credit_card` \| `debit_card` \| `bank_transfer` \| `cash` … (enumerated; PNG shows "Credit Card") |
| `status` | text/enum | `complete` \| `pending` \| `failed` (default `complete`) |
| `direction` | text/enum | **`income` \| `expense`** — the canonical signed framing |
| `amount_minor` | bigint | **minor units** (per `Money`); always ≥ 0; sign conveyed by `direction` |
| `currency` | text | e.g. `USD` |
| `receipt` | text | opaque reference string (e.g. `8C52d5DKDJ5`) |
| `occurred_at` | timestamptz | the transaction date (display + ordering) |
| `created_at` / `updated_at` | timestamptz | defaults `now()` |

Indexes: `(user_id, occurred_at desc, id)` for cursor pagination; `(account_id, occurred_at desc, id)` for per-account history; `(user_id, category_id)` for breakdown.

**Credit/Debit mapping:** the `account-history` projection labels `direction` as **`Credit` = income**, **`Debit` = expense** — same column, relabeled. No separate type column.

---

## 3. Canonical entity & projections

```ts
type Transaction = {
  id: string
  name: string
  shopName: string
  category: string        // category.label
  categoryIcon: string    // category.icon
  date: Date              // occurred_at
  paymentMethod: string
  status: 'complete' | 'pending' | 'failed'
  direction: 'income' | 'expense'
  amount: Money
  receipt: string
}
```

Projections (selected per consumer; all subsets of the above):
- **list preview** (Overview §2.4): `id, name, shopName, category, categoryIcon, amount, direction, date`.
- **spending table** (Transactions §2.11 `spending`): `id, name, shopName, category, categoryIcon, date, paymentMethod, direction, amount`.
- **account-history** (Account Details §2.11 `account-history`): `id, date, status, type (Credit|Debit derived from direction), receipt, amount`.

---

## 4. DAL functions (`db/dal/transactions.ts`, `server-only`)

All resolve the current session and **scope by `user_id`**; unauthenticated → throw `UnauthorizedError`.

| Function | Signature | Notes |
|----------|-----------|-------|
| `getRecent` | `(limit = 5) → Transaction[]` | newest first; Overview preview |
| `list` | `({ direction?, cursor?, limit = 10 }) → { rows: Transaction[], hasMore, nextCursor? }` | optional `direction` filter (tabs); **`direction` omitted = All (no filter)**; cursor pagination |
| `getByAccount` | `(accountId, { cursor?, limit = 10 }) → { rows, hasMore, nextCursor? }` | **verifies the account belongs to the user** (IDOR → 404/throw); same paginated shape as `list` |

**Pagination:** cursor-based, encoding `(occurred_at, id)`; stable under inserts; `hasMore`/`nextCursor` returned. `limit` has a server default and a max cap.

---

## 5. Derived query modules (no own tables)

### 5.1 `statistics.getComparison`
`({ granularity: 'weekly' | 'monthly' }) → { current: Point[], previous: Point[], unit: Money, granularity }`, `Point = { label, value }`.
- Buckets the user's transactions over the current period vs the previous period (weekly → per-day buckets; monthly → per-month Jan–Dec). `value` is summed `amount_minor` (the chart plots spend; confirm income vs expense scope — default **expense** per "Expenses Comparison" framing).
- Used by Overview (weekly) and Expenses (monthly).

### 5.2 `expenseCategories.getBreakdown`
`(period: Period, { withItems = false }) → CategorySpend[]`
```ts
type CategorySpend = {
  category: string; icon: string; amount: Money
  pctChange: number; direction: 'up' | 'down'   // vs previous period
  period: Period
  items?: CategoryLineItem[]                      // only when withItems
}
type CategoryLineItem = { name: string; amount: Money; date: Date }
```
- Groups `expense` transactions by category for `period`, sums, compares to the previous period for `pctChange`/`direction`.
- `withItems: true` (Expenses screen) attaches each category's line items (cap to a sensible recent N — e.g. latest 5 per category; document the cap, don't silently truncate). `withItems` omitted/false (Overview tiles) returns summary only.

Both modules live in the transactions DAL, are `server-only`, and scope by `user_id`.

---

## 6. Security

- Every function verifies the session and filters by `user_id` (per Backend Architecture DAL rules). No function accepts a `userId` argument from the caller.
- `getByAccount` additionally verifies `account.user_id === session.user.id` before returning rows (prevents reading another user's account history — IDOR).
- Read-only domain: no mutation functions exposed.

---

## 7. Validation & enums

- `direction`: `income | expense`. `status`: `complete | pending | failed`. `paymentMethod`: enumerated set (extendable).
- `amount_minor` ≥ 0 (integer); currency required.
- Pagination `limit`: clamp to `[1, MAX]` (e.g. 50).
- Cursor: opaque, validated; invalid cursor → empty/first page or error (decide; recommend treat invalid as first page).

---

## 8. Testing

- **Schema/migration:** drizzle-kit generates a committed migration for `category` + `transaction`; CI drift check passes.
- **DAL (disposable Postgres):**
  - `getRecent`/`list` return only the current user's rows, newest first; `direction` filter works; pagination is stable and `hasMore`/`nextCursor` correct.
  - **IDOR:** `getByAccount` with an account owned by another user returns nothing/throws (does not leak).
  - `getComparison` buckets correctly for weekly/monthly; `getBreakdown` sums per category and computes `pctChange`/`direction`; `withItems` attaches capped items.
  - Money handled as integer minor units throughout; no float.

---

## 9. Acceptance criteria

1. `category` + `transaction` tables exist in `db/schema/` with the columns/indexes above and a committed drizzle-kit migration.
2. `getRecent`, `list`, `getByAccount` return the documented projections, user-scoped, with cursor pagination on `list`/`getByAccount`.
3. `statistics.getComparison` and `expenseCategories.getBreakdown` are implemented in the transactions DAL (no own tables) and return the documented shapes.
4. All functions are `server-only`, session-verified, `user_id`-scoped; `getByAccount` is ownership-verified (IDOR-safe).
5. Tests in §8 pass, including the IDOR case.

---

## 10. Open questions / notes

- **Transaction ingestion/seeding:** no UI creates transactions, so the ledger needs a **seed/import path** to have data (dev seed script at minimum; real ingestion — bank sync/import — is a future feature/spec). Flagged, not built here.
- **`getComparison` scope:** confirm whether the chart plots expense-only, income-only, or net. Default expense (matches "Expenses Comparison"); Overview "Statistics" may want net — confirm with product.
- **Category set (shared contract):** the seed list (Housing, Food, Transportation, Entertainment, Shopping, Others, …) is a **shared artifact** — both this domain (`transaction.category_id`) and the goals domain (`category_goal.category_id`) depend on it. It must be seeded as part of the transactions/categories migration, before goals. Custom categories deferred; default fixed seeded reference.
- **`paymentMethod` / `status` enums** finalized here; extend as needed.
