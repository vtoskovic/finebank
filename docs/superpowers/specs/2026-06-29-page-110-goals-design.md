# Page 110 — Goals — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `110. Goals` (+ `110.1` Adjust-savings-goal modal, `110.2` Adjust-category-goal modal) · PNGs: `layers/goals.png`, `layers/goals1.png`, `layers/goals2.png`
**Route:** `/goals`
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Goals = active nav).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `GoalGauge` (§2.2), `SavingSummaryChart` (§2.14), `CategoryGoalCard` (§2.15), `GoalEditModal` (§2.16).
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL reads; adjust via Server Actions.
- [Overview spec](./2026-06-29-page-104-overview-design.md) — seeded `goals.getCurrentGoal` / `updateGoal`; the savings modal is shared with 104.1.

---

## 1. Purpose

The goals hub: track the monthly savings goal (target vs achieved), view a saving trend over time, and set per-category budget goals — each adjustable inline.

---

## 2. Layout (from `layers/goals.png`)

Inside the shell content region:

1. **Heading** — "Goals".
2. **Row 1, left — Savings Goal card:** date-range selector ("01 May ~ 31 May"), Target Achieved ($12,500), This month Target ($20,000), **`GoalGauge`** (Target vs Achievement), **Adjust Goal** button (pencil) → opens 110.1.
3. **Row 1, right — Saving Summary card:** **`SavingSummaryChart`** (line/area) with a month dropdown (Mar 2022) and legend "This month / Same period last month".
4. **Expenses Goals by Category** — heading + grid of **`CategoryGoalCard`** (Housing, Food, Transportation, Entertainment, Shopping, Others — illustrative); each shows icon, category, goal amount, **Adjust** (pencil) → opens 110.2.

Responsive: row 1 stacks on smaller screens; the category grid collapses to fewer columns.

### Widget → data / action source

| Element | Catalog component | Domain function |
|---------|-------------------|-----------------|
| Savings Goal gauge | `GoalGauge` | `goals.getCurrentGoal()` |
| Adjust Goal (savings) | `GoalEditModal` (`target-and-present`) | `goals.updateGoal({ targetAmount, achievedAmount })` |
| Saving Summary | `SavingSummaryChart` | `goals.getSavingSummary({ range })` |
| Category goals grid | `CategoryGoalCard` × N | `goals.getCategoryGoals(period)` |
| Adjust (category) | `GoalEditModal` (`target-only`) | `goals.updateCategoryGoal({ categoryKey, targetAmount })` |

---

## 3. Data flow

Server Component (`app/(dashboard)/goals/page.tsx`) reads `getCurrentGoal`, `getSavingSummary`, and `getCategoryGoals` (auth + user-scoped via the DAL), in parallel, and passes data to the widgets. Charts and the modals are `"use client"` leaves. Adjust actions are Server Actions that `revalidatePath('/goals')` (and `/` for the savings goal, since Overview shows the same gauge).

---

## 4. `110.1` — Adjust Savings Goal modal (state)

Triggered by **Adjust Goal** on the Savings Goal card. `GoalEditModal` `target-and-present` variant (from `goals1.png`): **Target Amounts** (`$500000`) + **Present Amounts** ("Write presents amounts here") + **Save** + close (X).

- **Field mapping:** Target Amounts → `targetAmount`; Present Amounts → `achievedAmount` (present == achieved, per the shared goal contract).
- **Behavior:** Save → `goals.updateGoal({ targetAmount, achievedAmount })`; on success close + revalidate `/goals` and `/`.
- **This is the same modal as Overview 104.1** — one component, reused.

## 5. `110.2` — Adjust Category Goal modal (state)

Triggered by **Adjust** on a `CategoryGoalCard`. `GoalEditModal` `target-only` variant (from `goals2.png`): **Target Amounts** (`$500000`) + **Save** + close (X) — no Present field.

- **Behavior:** Save → `goals.updateCategoryGoal({ categoryKey, targetAmount })` for the specific category (keyed by the stable `categoryKey`, not the display label); on success close + revalidate `/goals`.
- **Validation:** amount required, numeric, non-negative.

---

## 6. Domain data contract (extends the goals domain)

- **Savings goal** (seeded by Overview): `goals.getCurrentGoal()` → `{ targetAmount: Money, achievedAmount: Money, period: Period }`; `updateGoal({ targetAmount, achievedAmount })` (Server Action).
- **Saving summary** (new, derived): `goals.getSavingSummary({ range })` → `{ current: Point[], previous: Point[], unit: Money, range }` — a savings trend over the range vs the same period prior. Derived over the transactions/goals data.
- **Category goals** (new): `goals.getCategoryGoals(period)` → `CategoryGoal[] = { category, icon, targetAmount: Money }[]`; `updateCategoryGoal({ category, targetAmount })` (Server Action). These are **budget targets per category** — distinct from the expense-category *breakdown* (actual spend) used on Overview/Expenses.

The goals domain BE spec (just-in-time) defines the savings-goal record + a category-goal table (per user, per category) + these DAL functions/actions. All amounts shared `Money`; periods typed `Period`. Updates are ownership-scoped (IDOR-safe).

---

## 7. Accessibility & responsive

- "Goals" / "Expenses Goals by Category" headings; gauge + line chart have text/`aria` summaries; dropdowns are accessible menus.
- Adjust buttons open accessible `GoalEditModal`s (focus-trap, Escape, labeled by heading).
- Amounts via `formatMoney`; arrows/accents token-colored.
- Row 1 stacks; category grid responsive; no horizontal overflow.

---

## 8. Acceptance criteria

1. `/goals` (Goals nav active) renders the Savings Goal card + Saving Summary chart + category goals grid matching `layers/goals.png`, using the catalog widgets + tokens.
2. Data from `getCurrentGoal`, `getSavingSummary`, `getCategoryGoals`, server-side, user-scoped via the DAL.
3. **Adjust Goal** opens the `target-and-present` modal (110.1) → `updateGoal`; gauge + Overview update (revalidate `/goals`, `/`).
4. A category **Adjust** opens the `target-only` modal (110.2) → `updateCategoryGoal` for that category; grid updates.
5. Both modals validate amounts and are accessible; charts are client leaves with the non-linear axis.
6. Amounts via shared `Money`/`formatMoney`; no raw hex; responsive.

---

## 9. Open questions / notes

- `110.1` and `110.2` are **states of 110** (modal overlays), not routes — consistent with the index's variant rule.
- **Date-range selector** on the Savings Goal card ("01 May ~ 31 May") and the Saving Summary **month dropdown** drive their respective queries; both use the typed `DateRange` (catalog §4), not bare strings. The exact range options are a goals-domain detail.
- **Charting library still pending** (Recharts, per widget catalog §6) — needed for `GoalGauge` + `SavingSummaryChart` (line/area) + the banded y-axis. Confirm before implementing chart widgets.
- **`getSavingSummary`** derivation (what counts as "saving" per day) is defined in the goals/transactions domain spec.
- This screen completes the goals domain contract (savings goal + category goals + saving summary).
