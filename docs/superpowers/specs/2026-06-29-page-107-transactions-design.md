# Page 107 — Transactions — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `107. Transactions` · PNG: `layers/transactions.png`
**Route:** `/transactions`
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Transactions = active nav).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `TransactionTable` (§2.11, `spending` preset + tabs).
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL reads, server-side filtering/pagination.
- [Overview spec](./2026-06-29-page-104-overview-design.md) / [Account Details spec](./2026-06-29-page-106-account-details-design.md) — same transactions domain (other projections).

---

## 1. Purpose

The full transaction ledger for the user: a filterable (All / Revenue / Expenses), paginated table of every transaction. The "View All" target from Overview's Recent Transaction widget.

---

## 2. Layout (from `layers/transactions.png`)

Inside the shell content region:

1. **Heading** — "Recent Transaction".
2. **Tabs** — **All · Revenue · Expenses** (All active by default).
3. **`TransactionTable`** (`spending` preset) — columns **Items** (icon + name) · **Shop Name** · **Date** · **Payment Method** · **Amount**; rows e.g. `🎮 GTR 5 · Gadget & Gear · 17 May 2023 · Credit Card · $160.00`.
4. **Load More** button.

Responsive: the table scrolls horizontally within its card on small screens; no page-level horizontal overflow.

### Widget → data / action source

| Element | Catalog component | Domain function |
|---------|-------------------|-----------------|
| Tabs + table + Load More | `TransactionTable` (`spending`, tabs) | `transactions.list({ direction?, cursor, limit })` |

---

## 3. Data flow & filtering

Server Component (`app/(dashboard)/transactions/page.tsx`) reads the first page via `transactions.list(...)` (auth + user-scoped in the DAL).

- **Tabs filter server-side** (unlike Overview's in-memory preview): All → no filter; Revenue → `direction: 'income'`; Expenses → `direction: 'expense'`. Changing a tab re-queries and **resets pagination** to page 1. Implemented via a search param (e.g. `?tab=revenue`) so the filtered list is server-rendered and shareable.
- **Load More** appends the next page (cursor-based) within the active filter; `"use client"` trigger calling a server action/route.

---

## 4. Domain data contract (transactions domain — primary seeding)

This screen most fully exercises the transactions domain. The rich entity and its projections:

- **`Transaction`** — the **canonical** transactions entity (single source of truth; the transactions BE spec implements it, every widget/projection subsets it): `{ id, name, shopName, category, categoryIcon, date, paymentMethod, status, direction: 'income'|'expense', amount: Money, receipt }`.
  - Projections: `getRecent`/§2.4 list preview and §2.11 `spending` preset use the name/shopName/category/paymentMethod fields; the §2.11 `account-history` preset (106) uses status/type(Credit-Debit)/receipt. `status` is carried on the entity for the **account-history** preset (106) and is **not** shown on this Transactions screen (no Status column in `transactions.png`).
- **`transactions.list({ direction?, cursor?, limit })`** → `{ rows: Transaction[], hasMore, nextCursor? }`. `limit` has a **server default** (e.g. 10); cursor-based pagination for stable Load More.
- Existing projections of the same `transaction` table: `getRecent(limit)` (Overview list preview, §2.4), `getByAccount(accountId, …)` (Account Details table, §2.11 `account-history`).

**Direction vs Credit/Debit (resolves review item):** the canonical ledger column is `direction: 'income' | 'expense'`. The Account-Details framing **`Credit`/`Debit` maps 1:1**: `Credit = income` (money in), `Debit = expense` (money out). It is the *same* attribute relabeled per presentation — not a second column. The `spending` preset shows `direction` via amount color (`income`/`expense`); the `account-history` preset labels it Credit/Debit.

**`status`** is typed as `string` for now; the value set (e.g. `Complete | Pending | Failed`) and any status→styling map are finalized in the transactions domain BE spec, not hard-coded in the widget.

---

## 5. Accessibility & responsive

- "Recent Transaction" is the page `<h1>`; tabs are an accessible tablist (`role="tab"`/`aria-selected`); the table uses real `<table>` semantics (`<th scope>`).
- Load More is a button; newly appended rows announced (`aria-live` / focus management).
- Amount cells colored `income`/`expense` per `direction`, via tokens.
- Table scrolls inside its card on small screens; no page horizontal overflow.

---

## 6. Acceptance criteria

1. `/transactions` (Transactions nav active) renders the tabs + table + Load More matching `layers/transactions.png`, using `TransactionTable` (`spending` preset) + tokens.
2. Rows come from `transactions.list(...)`, server-side, user-scoped via the DAL.
3. Tabs filter **server-side** (All/Revenue/Expenses) and reset pagination; the active tab is reflected in the URL.
4. Load More appends the next cursor page within the active filter; hides when `hasMore` is false.
5. Amounts use shared `Money`/`formatMoney`, colored by `direction`; no raw hex.
6. Table is semantic and responsive (horizontal scroll within card).

---

## 7. Open questions / notes

- **Row click / detail:** the PNG shows no per-row action; rows are display-only here. (Per-transaction detail, if needed later, is a separate spec.)
- **Search:** the global header search is still a deferred feature (app-shell); it is not the tab filter.
- **`paymentMethod`** value set (Credit Card, etc.) enumerated in the transactions domain spec.
- This screen + 104 + 106 fully define the transactions domain contract; the transactions BE spec (table + DAL + `list`/`getRecent`/`getByAccount`) is the natural next BE spec.
