# Domain — Bills — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Type:** Backend / domain spec — `bill` table + read DAL.
**Depends on:** [Data Layer spec](./2026-06-29-data-layer-orm-design.md) · [Backend Architecture spec](./2026-06-29-backend-architecture-design.md).
**Consumed by:** Overview (104, Upcoming Bill preview) · Bills (108, full table).

> Canonical owner of the `Bill` entity (catalog §2.3/§2.12).

---

## 1. Purpose

Persist the user's upcoming bills/subscriptions and expose read APIs for the Overview preview and the full Bills table. **Read-only** — no spec'd screen adds/edits/pays a bill (deferred, §8).

---

## 2. Schema (Drizzle / Postgres)

### `bill`

| Column | Type | Notes |
|--------|------|-------|
| `id` | text PK | |
| `user_id` | text FK → `user.id` | **indexed** |
| `merchant_name` | text | e.g. "Figma" |
| `merchant_logo` | text nullable | logo identifier (maps to a brand mark; generic fallback) |
| `plan_name` | text | e.g. "Yearly Plan" |
| `description` | text | the paragraph shown in the Bills table |
| `due_date` | date | next due date (drives ordering + the date chip) |
| `last_charge_date` | date | "Last Charge" |
| `amount_minor` | bigint | minor units (per `Money`) |
| `currency` | text | |
| `created_at` / `updated_at` | timestamptz | |

Index: `(user_id, due_date)`.

---

## 3. Entity

```ts
type Bill = {
  id: string
  dueDate: Date
  merchantName: string
  merchantLogo?: string
  planName: string
  description: string
  lastChargeDate: Date
  amount: Money
}
```
Item Description title (UI) = `"{merchantName} - {planName}"`.

---

## 4. DAL functions (`db/dal/bills.ts`, `server-only`)

Session-verified, `user_id`-scoped.

| Function | Signature | Notes |
|----------|-----------|-------|
| `getUpcoming` | `(limit = 2) → Bill[]` | Overview preview; soonest `due_date` first |
| `list` | `() → Bill[]` | Bills screen; ordered by `due_date` ascending |

(If the list can grow large, add cursor pagination later — reuse the transactions pattern. Not needed now.)

---

## 5. Security

- All functions session-verified and `user_id`-scoped. Read-only domain — no mutations.

---

## 6. Testing

- **Schema/migration:** drizzle-kit migration for `bill`; CI drift check passes.
- **DAL:** `getUpcoming`/`list` return only the current user's bills, ordered by due date; Money as minor units.

---

## 7. Acceptance criteria

1. `bill` table exists with the columns above + committed migration.
2. `getUpcoming(limit)` and `list()` return user-scoped `Bill[]` ordered by due date.
3. Functions `server-only`, session-verified, `user_id`-scoped.
4. Tests pass.

---

## 8. Open questions / notes

- **Bill management** (add/edit/cancel subscription, "pay now") and reminders/notifications are **not in the kit** — future features/specs.
- **Logo resolution** (merchant → brand mark: bundled asset vs remote) is an implementation detail; generic icon fallback when unknown.
- **Seed:** needs a dev seed to populate the dashboard.
