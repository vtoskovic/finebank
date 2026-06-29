# Page 109 — Expenses — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `109. Expenses` · PNG: `layers/expenses.png`
**Route:** `/expenses`
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Expenses = active nav).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `StatisticsChart` (§2.5, monthly), `CategoryBreakdownCard` (§2.13).
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL reads.
- [Overview spec](./2026-06-29-page-104-overview-design.md) — seeded the statistics + expense-category breakdown queries (compact forms).

---

## 1. Purpose

A spending-analytics screen: a period-comparison chart of expenses over time, and an expanded per-category breakdown with each category's line items.

---

## 2. Layout (from `layers/expenses.png`)

Inside the shell content region:

1. **Heading** — "Expenses Comparison".
2. **`StatisticsChart`** (monthly) — "Monthly Comparison" dropdown, This vs Last period, Jan–Dec bars, non-linear y-axis (`$0…$250k`).
3. **Heading** — "Expenses Breakdown".
4. **Grid of `CategoryBreakdownCard`** (expanded) — each card: summary header (icon, category, total, % vs last month with colored arrow) + line items (e.g. Housing → House Rent $230 · 17 May 2023, Parking $20 · 17 May 2023). PNG shows Housing, Food, Transportation, Entertainment, Shopping, Others (illustrative).

Responsive: chart full-width; the breakdown grid stacks to fewer columns / single column on small screens.

### Widget → data source

| Element | Catalog component | Domain function |
|---------|-------------------|-----------------|
| Comparison chart | `StatisticsChart` (monthly) | `statistics.getComparison({ granularity: 'monthly' })` |
| Expanded breakdown grid | `CategoryBreakdownCard` × N | `expenseCategories.getBreakdown(period, { withItems: true })` |

---

## 3. Data flow

Server Component (`app/(dashboard)/expenses/page.tsx`) reads both queries (auth + user-scoped in the DAL) and passes data to the widgets. Reads run in parallel. The chart is a `"use client"` leaf (charting lib); the granularity dropdown drives the query (monthly here, but the widget supports weekly too). Breakdown cards are server-rendered from props.

---

## 4. Domain data contract (reuses statistics + expense-category breakdown)

- **`statistics.getComparison({ granularity })`** → `{ current: Point[], previous: Point[], unit: Money, granularity }` — derived over the transactions domain (shared with Overview, which passes `weekly`).
- **`expenseCategories.getBreakdown(period, { withItems })`** → `CategorySpend[]`. With `withItems: true`, each `CategorySpend` includes `items: CategoryLineItem[]` (`{ name, amount: Money, date }`) — the per-category transactions shown in the expanded cards. Overview calls the same function **without** `withItems` (compact tiles ignore `items`).

Both are derived query modules over the `transaction` table (no own tables), per the data-layer spec. Amounts use shared `Money`; the period is the typed `Period`.

---

## 5. Accessibility & responsive

- "Expenses Comparison" / "Expenses Breakdown" are headings; chart has a text/table fallback or `aria` summary; the granularity dropdown is an accessible menu.
- Each breakdown card has an accessible heading (category); line items are a list.
- % change arrows colored via `income`/`expense` tokens; amounts via `formatMoney`.
- Chart full-width; grid responsive; no horizontal overflow.

---

## 6. Acceptance criteria

1. `/expenses` (Expenses nav active) renders the monthly comparison chart + expanded breakdown grid matching `layers/expenses.png`, using `StatisticsChart` (monthly) + `CategoryBreakdownCard` + tokens.
2. Chart data from `statistics.getComparison({ granularity: 'monthly' })`; breakdown from `getBreakdown(period, { withItems: true })`; both server-side, user-scoped via the DAL.
3. Expanded cards show summary header + line items; compact Overview tiles remain unaffected (same function, no `items`).
4. Amounts via shared `Money`/`formatMoney`; % arrows token-colored; no raw hex.
5. Chart is a client leaf with the non-linear axis; breakdown server-rendered; layout responsive.

---

## 7. Open questions / notes

- **Chart granularity:** widget supports weekly/monthly; this screen defaults to monthly. Whether the dropdown offers more ranges (e.g. yearly) is deferred to the statistics domain spec.
- **Line-item source:** `items` are the category's transactions for the period; the exact cap (top N per category vs all) is a statistics/breakdown-query detail — note a sensible default (e.g. show recent N with the card) in the domain spec.
- **Charting library still pending** (Recharts, per widget catalog §6) — needed to implement `StatisticsChart`. The **non-linear/banded y-axis** (`$0/$2k/$10k/$50k/$250k`) is the riskiest unconfirmed item; verify the chosen lib supports a custom scale before building.
- This screen + Overview fully define the statistics + expense-breakdown queries; both live in the transactions domain BE spec (no separate tables).
