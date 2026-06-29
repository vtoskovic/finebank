# Page 104 — Overview (Dashboard) — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `104. Overview` (+ `104.1` Edit-Goal-Target modal state) · PNGs: `layers/overview.png`, `layers/overview1.png`
**Type:** Screen (frontend / composition) spec — composes the shell + widgets; consumes domain DAL functions.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Overview = active nav).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — all widgets used here.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — Server Components read via DAL; modal save via Server Action.
- Domain specs (written just-in-time, see §5): transactions, accounts, bills, goals, expense-categories.

---

## 1. Purpose

The landing screen after login. A read-mostly financial summary: total balance + cards, savings-goal progress, upcoming bills, recent transactions, weekly statistics, and an expense-category breakdown. One inline write: editing the monthly goal target (`104.1`).

---

## 2. Layout (from `layers/overview.png`)

Renders in the shell's content region as a responsive grid.

**Row 1 (three columns):**
1. **Total Balance** — `BalanceCard` + `CreditCardCarousel`.
2. **Goals** — `GoalGauge` (with edit pencil → `104.1`).
3. **Upcoming Bill** — `BillList` (preview; header "View All →" → `/bills`).

**Row 2:**
4. **Recent Transaction** (left column) — tabbed `TransactionList` (All/Revenue/Expenses; header "View All →" → `/transactions`).
5. **Statistics** (right, upper) — `StatisticsChart` (Weekly Comparison; period dropdown; This week vs Last week).
6. **Expenses Breakdown** (right, lower) — `CategoryCard` grid (PNG shows Housing, Food, Transportation, Entertainment, Shopping, Others — *illustrative*; the grid renders whatever `getBreakdown` returns), "*Compare to last month".

Exact column spans/responsive collapse finalized in implementation; below the breakpoint the grid stacks to a single column.

### Widget → data source

| Widget | Catalog component | Domain function (§5) |
|--------|-------------------|----------------------|
| Total Balance | `BalanceCard` + `CreditCardCarousel` | `accounts.getOverviewBalance()` |
| Goals | `GoalGauge` | `goals.getCurrentGoal()` |
| Upcoming Bill | `BillList` | `bills.getUpcoming(limit)` |
| Recent Transaction | `TransactionList` | `transactions.getRecent(limit)` |
| Statistics | `StatisticsChart` | `statistics.getComparison({ granularity: 'weekly' })` |
| Expenses Breakdown | `CategoryCard` grid | `expenseCategories.getBreakdown(period)` |

---

## 3. Data flow

Overview is a Server Component (`app/(dashboard)/page.tsx`). It calls the domain DAL functions above (each enforcing auth + scoping to the current user), then passes typed, formatted data into the presentational widgets. Reads can run in parallel. No client-side fetching; interactive widget bits (tabs, carousel, chart, dropdown) are `"use client"` leaves receiving props.

---

## 4. `104.1` — Edit Goal Target modal (state)

Triggered by the **pencil** on the Goals widget. Uses the foundation `Modal`.

- **Contents (from `layers/overview1.png`):** close (X); **Target Amounts** input (placeholder `$500000`); **Present Amounts** input ("Write presents amounts here"); **Save** button (`primary`).
- **Components:** `GoalEditModal` (catalog §2.16, `target-and-present` variant) — `Modal` + two currency `Input`s + Save. Same modal reused by Goals savings (110.1).
- **Field mapping:** "Target Amounts" → `targetAmount`; "Present Amounts" → `achievedAmount` (present == achieved).
- **Behavior:** Save → Server Action `goals.updateGoal({ targetAmount, achievedAmount })` (auth + ownership enforced in the DAL). On success: close modal, `revalidatePath('/')` so the `GoalGauge` reflects new values. Validation: amounts required, numeric, non-negative.
- **Close:** X, overlay click, or Escape (per Modal component).
- **State:** modal open/closed (client); field values; `isSaving`; field errors.

---

## 5. Domain data contract (seeds the domain specs)

Overview is the first consumer of every dashboard domain. The functions below are the **interface** Overview needs; each domain's full Drizzle schema + DAL + actions are written in its own BE spec (just-in-time), implementing these signatures:

- **accounts:** `getOverviewBalance()` → `{ totalBalance: Money, accountsLabel: string, cards: BankAccount[] }` (`BankAccount` = the accounts-domain entity; `totalBalance` is the account-aggregate, independent of carousel selection)
- **goals:** `getCurrentGoal()` → `{ targetAmount: Money, achievedAmount: Money, period: Period }`; `updateGoal({ targetAmount, achievedAmount })` (Server Action). Note: the modal's "Present Amounts" field maps to `achievedAmount` — present == achieved, one value.
- **bills:** `getUpcoming(limit)` → `Bill[]`
- **transactions:** `getRecent(limit)` → `Transaction[]` — `limit` applies to the **combined** list; the All/Revenue/Expenses tabs filter this fetched set **in-memory on the client** (a preview, so Revenue/Expenses tabs show ≤ `limit` rows). The full, server-filtered list lives on `/transactions`.
- **statistics (derived query, not a table):** `getComparison({ granularity: 'weekly' })` → `{ current: Point[], previous: Point[], unit: Money, granularity }` — computed over the transactions domain. (Overview uses weekly; Expenses uses monthly.)
- **expense-category breakdown (derived query, not a table):** `getBreakdown(period)` → `CategorySpend[]` — transactions aggregated by category vs. previous period.

All amounts are the shared `Money` type (minor units), formatted via `formatMoney` (Data Layer §6.1); `Period` is the shared typed period. All reads scoped to the authenticated user (IDOR-safe per Backend Architecture).

---

## 6. Accessibility & responsive

- Each widget `WidgetCard` has an accessible heading; "View All" are real links.
- TransactionList tabs are an accessible tablist; carousel controls are labeled buttons; chart has a text/table fallback or `aria` summary.
- Edit-goal `Modal` is focus-trapped, Escape-closable, labelled by its heading.
- Grid stacks to one column on small screens; no horizontal overflow; sidebar becomes the shell's drawer.

---

## 7. Acceptance criteria

1. `/` (within the dashboard shell, Overview nav active) renders all six widgets matching `layers/overview.png`, using catalog widgets + tokens.
2. Each widget displays real, user-scoped data from its domain function (§2/§5); reads happen server-side via the DAL.
3. TransactionList tabs filter All/Revenue/Expenses; "View All" links route to `/transactions` and `/bills`.
4. The Goals pencil opens the Edit Goal Target modal (`104.1`); Save persists via `goals.updateGoal`, closes, and the gauge updates (revalidated).
5. Modal validates amounts and is fully accessible (focus trap, Escape, overlay close).
6. Layout is responsive (stacks on small screens); chart/carousel/tabs are client leaves, the rest server-rendered.
7. Amounts format via the shared helper; no raw hex in any widget.

---

## 8. Testing

- **Component (Vitest + RTL):** Overview composes widgets from mock data; tab filtering; modal open/validate/save (mocked action); "View All" links.
- **Integration (deferred to domain/backend plans):** real DAL reads are user-scoped (IDOR), goal update persists + revalidates, parallel reads.

---

## 9. Notes

- `104.1` is a **state of 104**, not a separate route (modal overlay) — consistent with the index's variant handling.
- Domain BE specs are the natural next specs; Overview defines their contract. **With tables:** transactions, accounts, bills, goals (+ a categories reference). **Derived query modules over transactions (no own table):** statistics (weekly comparison) and expense-category breakdown. Several are reused by later screens (Balances, Transactions, Bills, Expenses, Goals).
- **Charting library** (Recharts, pending confirmation per widget catalog §6) is needed to implement `GoalGauge` + `StatisticsChart`, not to finalize this spec.
