# Page 108 — Bills — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `108. Bills` · PNG: `layers/bills.png`
**Route:** `/bills`
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Bills = active nav).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `BillsTable` (§2.12).
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL reads.
- [Overview spec](./2026-06-29-page-104-overview-design.md) — first seeded the **bills** domain (preview).

---

## 1. Purpose

The full list of the user's upcoming bills/subscriptions — due date, merchant, plan + description, last charge, and amount. The "View All" target from Overview's Upcoming Bill widget.

---

## 2. Layout (from `layers/bills.png`)

Inside the shell content region:

1. **Heading** — "Upcoming Bills".
2. **`BillsTable`** — columns **Due Date** (date chip: month + day) · **Logo** (merchant mark) · **Item Description** (title `"{merchant} - {plan}"` + description paragraph) · **Last Charge** (date) · **Amount** (boxed). Rows e.g. *Figma – Yearly Plan · 14 May 2022 · $150*, *Adobe Inc – Yearly Plan · 17 Jun 2022 · $559* (illustrative).

Responsive: table scrolls horizontally within its card on small screens; no page-level horizontal overflow.

### Widget → data source

| Element | Catalog component | Domain function |
|---------|-------------------|-----------------|
| Bills table | `BillsTable` | `bills.list()` → `Bill[]` |

---

## 3. Data flow

Server Component (`app/(dashboard)/bills/page.tsx`) reads `bills.list()` (auth + user-scoped in the DAL) and renders the table. No mutations on this screen (read-only view per the PNG). No client interactivity required beyond responsive layout — can be fully server-rendered.

---

## 4. Domain data contract (extends the bills domain seeded by Overview)

- **`Bill`** = `{ id, dueDate, merchantName, merchantLogo?, planName, description, lastChargeDate, amount: Money }`.
- `bills.getUpcoming(limit)` → `Bill[]` — the Overview preview (already seeded).
- `bills.list()` → `Bill[]` — the full list for this screen, ordered by `dueDate` ascending.

The bills domain BE spec (just-in-time) defines the `bill` table + these DAL functions. `merchantLogo` is a logo asset/identifier (brand mark); the renderer maps known merchants to logos and falls back to a generic icon. Amounts are shared `Money`.

---

## 5. Accessibility & responsive

- "Upcoming Bills" is the page `<h1>`; table uses real `<table>` semantics (`<th scope>`).
- Merchant logos have accessible alt text (merchant name); the date chip is readable as a date.
- Table scrolls inside its card on small screens; no page horizontal overflow.

---

## 6. Acceptance criteria

1. `/bills` (Bills nav active) renders the upcoming-bills table matching `layers/bills.png`, using `BillsTable` + tokens.
2. Rows come from `bills.list()`, server-side, user-scoped via the DAL, ordered by due date.
3. Item Description renders `"{merchant} - {plan}"` + description; Amount uses shared `Money`/`formatMoney`.
4. Merchant logos render with a generic-icon fallback; table is semantic and responsive.
5. No raw hex; no client fetching needed.

---

## 7. Open questions / notes

- **Read-only screen.** The PNG shows no add/edit/pay actions or pagination. Bill management (add/edit/cancel a subscription, "pay now") is **not in the kit** — out of scope here; a future feature/spec if needed.
- **Pagination:** not shown (few rows). If the bill list can grow large, add Load More later (reuse the pattern from `TransactionTable`); not required now.
- **Logo mapping:** the strategy for resolving merchant → brand logo (bundled asset vs. remote) is an implementation detail; default to a generic icon when unknown.
- This screen + Overview fully seed the bills domain; the bills BE spec (`bill` table + `getUpcoming`/`list`) is straightforward.
