# Domain — Goals — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Type:** Backend / domain spec — `savings_goal` + `category_goal` tables, goals DAL + actions, derived saving-summary.
**Depends on:** [Data Layer spec](./2026-06-29-data-layer-orm-design.md) · [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) · [Transactions domain spec](./2026-06-29-domain-transactions-design.md) (saving-summary derives from the ledger) · [Accounts/Categories: `category` ref](./2026-06-29-domain-transactions-design.md) (category goals reference `category`).
**Consumed by:** Overview (104, savings GoalGauge + 104.1 edit) · Goals (110, savings card + saving-summary + category goals + 110.1/110.2 edits).

---

## 1. Purpose

Persist the user's **savings goal** (monthly target vs achieved) and **per-category budget goals**, expose read/update APIs for both, and provide a derived **saving-summary** trend for the Goals chart.

---

## 2. Schema (Drizzle / Postgres)

### 2.1 `savings_goal`
One row per user per period (month).

| Column | Type | Notes |
|--------|------|-------|
| `id` | text PK | |
| `user_id` | text FK → `user.id` | indexed |
| `period_month` / `period_year` | int | the `Period` |
| `target_minor` | bigint | target amount (minor units) |
| `achieved_minor` | bigint | achieved/"present" amount (minor units; user-entered) |
| `currency` | text | |
| `created_at` / `updated_at` | timestamptz | |

Unique: `(user_id, period_year, period_month)`.

### 2.2 `category_goal`
Per user, per category, per period — the budget target for a category.

| Column | Type | Notes |
|--------|------|-------|
| `id` | text PK | |
| `user_id` | text FK → `user.id` | indexed |
| `category_id` | text FK → `category.id` | the transactions-domain `category` ref |
| `period_month` / `period_year` | int | |
| `target_minor` | bigint | budget target (minor units) |
| `currency` | text | |
| `created_at` / `updated_at` | timestamptz | defaults `now()` (data-layer §6 convention) |

Unique: `(user_id, category_id, period_year, period_month)`.

> **Migration prerequisite:** `category_goal.category_id` FKs the transactions-domain `category` table — the transactions/categories migration (incl. the category seed) must land **before** the goals migration.

---

## 3. Entities

```ts
type SavingsGoal   = { targetAmount: Money; achievedAmount: Money; period: Period }
type CategoryGoal  = { categoryKey: string; category: string; icon: string; targetAmount: Money }
// categoryKey = category.key (stable id for the Adjust round-trip); category/icon = display label + icon from `category`
```
"Present Amounts" (UI) maps to `achievedAmount` — present == achieved, one value.
The card carries `categoryKey` so the Adjust action round-trips a **stable identifier**, not the display label.

---

## 4. DAL functions (`db/dal/goals.ts`, `server-only`)

Session-verified, `user_id`-scoped.

| Function | Signature | Notes |
|----------|-----------|-------|
| `getCurrentGoal` | `() → SavingsGoal` | current period; if none, return a zeroed/default goal |
| `getCategoryGoals` | `(period: Period) → CategoryGoal[]` | joins `category_goal` × `category` |
| `getSavingSummary` | `({ range: DateRange }) → { current: Point[], previous: Point[], unit: Money, range }` | **derived entirely from the `transaction` ledger** (per-bucket net over `range` vs the same prior period). The goals tables hold one value per month and contribute **nothing** to the trend. No own table. (Net-vs-savings semantics: see §8.) |

### Server Actions (mutations — auth + ownership)

| Action | Signature | Notes |
|--------|-----------|-------|
| `updateGoal` | `({ targetAmount, achievedAmount }) → SavingsGoal` | **upsert** the current-period savings goal for the user (104.1 / 110.1) |
| `updateCategoryGoal` | `({ categoryKey, targetAmount }) → CategoryGoal` | upsert by **`categoryKey`** (resolved to `category_id` server-side), not the display label, for the current period (110.2) |

Mutations `revalidatePath('/goals')` and `/` (Overview gauge).

---

## 5. Security

- All functions session-verified, `user_id`-scoped. Upserts write only the current user's rows; no `userId` accepted from the caller (IDOR-safe).

---

## 6. Testing

- **Schema/migration:** drizzle-kit migrations for `savings_goal` + `category_goal`; CI drift check passes.
- **DAL:** `getCurrentGoal` returns the user's current goal (or default); `getCategoryGoals` joins labels/icons; `updateGoal`/`updateCategoryGoal` upsert idempotently and are user-scoped; `getSavingSummary` buckets correctly vs prior period.
- **IDOR:** upserts/reads never touch another user's rows.

---

## 7. Acceptance criteria

1. `savings_goal` + `category_goal` tables exist with the columns/uniques above + committed migrations.
2. `getCurrentGoal`, `getCategoryGoals`, `getSavingSummary` return the documented shapes, user-scoped.
3. `updateGoal` / `updateCategoryGoal` are ownership-scoped upsert Server Actions that revalidate `/goals` (+ `/` for savings).
4. `achievedAmount` ("Present") is persisted as part of `updateGoal`.
5. Tests in §6 pass (incl. IDOR).

---

## 8. Open questions / notes

- **`getSavingSummary` derivation:** what counts as "saving" per bucket — net (income − expense), or savings-account deltas? Default **net over the ledger**; confirm with product. Shares the banded-axis/charting concern (Recharts pending).
- **Default goal when none set:** return a zeroed `SavingsGoal` for the current period (so the gauge renders) rather than null.
- **Period source:** current month by default; the savings-card date-range and saving-summary month-dropdown select the period/range (typed `Period`/`DateRange`).
- **Seed:** dev seed for a sample savings goal + category goals.
