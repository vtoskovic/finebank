# Dashboard Widget Catalog — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Scope:** The recurring **composite widgets** used across dashboard screens (104–112). An extension of the design-system foundation — defined once here; screen specs compose them and pass data.
**Source:** `layers/overview.png` (most widgets visible) + other dashboard PNGs.
**Depends on:**
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — primitives (Button, Card, ListRow, Icon, etc.) + tokens.
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — widgets render inside the shell's content region.

> **Interface principle:** every widget is **presentational** — it receives typed data via props and renders. It does **not** fetch. Screens (Server Components) load data via domain DAL functions and pass it down. Interactive widgets (charts, tabs, carousel) are `"use client"` leaves.

---

## 1. Shared base

### WidgetCard
The white rounded container most widgets sit in.
- `surface` bg, `radius-lg`, `shadow-card`, padding.
- Optional **header**: `title` (left) + optional action slot (right, e.g. a "View All →" link or a dropdown).
- `children` = body.
- Props: `title?`, `action?` (ReactNode), `className?`.

Used by: nearly every widget below.

---

## 2. Widget inventory

For each: what it is, composition, the **data shape** it expects (fed by a domain), states, and where it's used.

### 2.1 BalanceCard + CreditCardCarousel
- **What:** "Total Balance" amount + a swipeable credit-card visual with Previous/Next and dot indicators.
- **Composition:** `WidgetCard` + foundation `CreditCard` + carousel controls (client).
- **Data:** `{ totalBalance: Money, accountsLabel: string, cards: BankAccount[] }` where `BankAccount = { id, type, bankName, brand, maskedNumber, balance: Money }` is the **accounts-domain entity** (named `BankAccount`, not `Account`, to avoid colliding with Better Auth's `account` table; and not `CreditCard`, which is a foundation *component*). → **accounts** domain. Example `accountsLabel`: `"All Accounts"`.
- **Total vs carousel:** `totalBalance` is the **account-aggregate** total ("All Accounts") and is **independent of carousel selection** — the carousel only swaps the displayed card visual and its own `balance`. Changing cards does not change the headline total.
- **State:** active card index (client); Previous/Next + dots.
- **Used by:** Overview, Balances.

### 2.2 GoalGauge
- **What:** radial gauge for "Target vs Achievement" + "Target Achieved" and "This month Target" stats; editable target (pencil).
- **Composition:** `WidgetCard` + gauge chart (client, charting lib) + two stat rows.
- **Data:** `{ targetAmount: Money, achievedAmount: Money, period: Period }`. → **goals** domain. The UI label "Present Amounts" (in the edit modal) maps to `achievedAmount` — "present" and "achieved" are the **same value**, not two fields. The gauge renders `achievedAmount` against `targetAmount`; the two stat rows show "Target Achieved" (`achievedAmount`) and "This month Target" (`targetAmount`).
- **State:** edit-target affordance (pencil) opens the Edit Goal modal (defined in the Overview spec / Goals domain).
- **Used by:** Overview, Goals.

### 2.3 BillList + BillRow (preview)
- **What:** "Upcoming Bill" compact **preview list**; each row = date chip (month + day), merchant logo/name, plan, "Last Charge — date", amount.
- **Composition:** `WidgetCard` (header with "View All →" → `/bills`) + `BillRow`s.
- **Data:** `Bill[]` (see §2.12 for the entity). → **bills** domain (`getUpcoming(limit)`).
- **Distinct from §2.12 `BillsTable`** — this is the compact preview; the full page is the table.
- **Used by:** Overview (preview).

### 2.4 TransactionList (tabbed) + TransactionRow
- **What:** "Recent Transaction" with tabs **All / Revenue / Expenses**; each row = category icon, name, sub-merchant/category, amount (colored `income`/`expense`), date.
- **Composition:** `WidgetCard` (header + "View All →") + tab control (client) + foundation `ListRow`s.
- **Data:** a projection of the **canonical `Transaction`** (defined in Transactions spec 107 §4) — here `{ id, name, shopName?, category, categoryIcon, amount: Money, direction, date }`. (Field is `shopName`, matching the canonical entity and the "Shop Name" column — not `merchant`.)
- **State:** active tab (client) filters by `direction`.
- **Used by:** Overview (recent), Transactions (full + filters), Balances.

### 2.5 StatisticsChart (bar)
- **What:** comparison bar chart — current period vs previous period — with a **granularity dropdown** (Weekly / Monthly) and legend.
- **Composition:** `WidgetCard` (header + dropdown) + bar chart (client, charting lib) + legend.
- **Data:** `{ current: Point[], previous: Point[], unit: Money, granularity: 'weekly'|'monthly' }` with `Point = { label: string, value: number }`. → **statistics** query module (derived from the transactions domain — not its own table). Legend labels adapt ("This week / Last week" or "This month / Last month"); the monthly view has Jan–Dec labels.
- **Y-axis:** the design uses a **non-linear (banded) scale** — ticks `$0, $2k, $10k, $50k, $250k`. The chart must use a custom/log-like axis, not a default linear axis, to match the design.
- **State:** selected granularity (drives the query).
- **Used by:** Overview (weekly), Expenses (monthly).

### 2.6 CategoryCard + ExpensesBreakdown grid (compact)
- **What:** "Expenses Breakdown" grid of **compact** category tiles; each = category icon, label, amount, % change with up/down arrow (colored), drill arrow.
- **Composition:** grid of `CategoryCard`s (each may use foundation `StatCard`-style layout).
- **Data:** `CategorySpend[] = { category, icon, amount: Money, pctChange: number, direction: 'up'|'down', period: Period, items?: CategoryLineItem[] }`. → expense-category **breakdown** (a transactions-domain aggregation grouped by category, compared to the previous period — not its own table). `CategoryLineItem = { name, amount: Money, date }`. The compact tile ignores `items`; the expanded card (§2.13) uses them. Category labels (Housing, Food, …) are illustrative; the grid renders whatever `CategorySpend[]` returns.
- **Used by:** Overview (compact).

### 2.7 StatCard (generic)
- **What:** small label + value (+ optional delta with colored arrow). The atom behind category tiles and other KPI displays.
- **Data:** `{ label, value, delta?: { pct, direction } }`.
- **Used by:** breakdown tiles, summary rows across screens.

### 2.8 AccountSummaryCard
- **What:** a full-width account tile (Balances grid): account type (title) + bank name & brand mark (top-right), masked account number + "Account Number" label, total amount + "Total amount" label, and two actions — **Remove** (text link) + **Details →** (`primary` button).
- **Composition:** `WidgetCard` + brand mark `Icon` + `Button` (primary, "Details") + text-link ("Remove").
- **Data:** `BankAccount` (see §2.1) — `{ id, type, bankName, brand, maskedNumber, balance: Money }`.
- **Actions (props/callbacks):** `onRemove(id)`, `Details` links to the account detail route. The widget stays presentational — the screen wires actions to domain server actions.
- **Used by:** Balances (grid). Detail route → Account Details (106).

### 2.9 AddAccountCard
- **What:** the trailing tile in the Balances grid: an **Add Accounts** (`primary` button) + **Edit Accounts** (text link), centered in an empty card.
- **Composition:** `WidgetCard` + `Button` (primary) + text link.
- **Data:** none. Emits `onAdd` / `onEdit`.
- **Used by:** Balances.

### 2.10 AccountDetailCard
- **What:** the account detail panel (Account Details screen): labeled field grid — Bank Name, Account Type, Balance, Branch Name, Account Number (the **only masked field**) — plus **Edit Details** (`primary` button) + **Remove** (text link). Balance renders the full `balance: Money` via `formatMoney`, same as the summary card (no abbreviated/rounded variant — only the account *number* is ever masked).
- **Composition:** `WidgetCard` + labeled field grid + `Button` + text link.
- **Data:** `BankAccountDetail = BankAccount & { branchName: string }` (the detail view of the accounts entity; balance is the full `Money`).
- **Actions:** `onEdit` (opens edit form), `onRemove(id)` (confirm → remove). Presentational; screen wires to server actions.
- **Used by:** Account Details (106).

### 2.11 TransactionTable (column-configurable, + optional tabs + Load More)
- **What:** the **tabular** presentation of transactions, paginated with a **Load More** button. **Column set is configurable** so the same widget serves multiple screens; optional All/Revenue/Expenses **tabs**.
- **Composition:** `WidgetCard` + optional tab control (client) + `<table>` + `Button` (Load More).
- **Column presets (documented):**
  - **`account-history`** (Account Details, 106): Date · Status · Transaction Type · Receipt · Amount.
  - **`spending`** (Transactions, 107): Items (icon+name) · Shop Name · Date · Payment Method · Amount.
- **Props:** `columns` (preset or column defs), `rows`, pagination `{ hasMore, nextCursor? }`, optional `tabs` (`'all'|'revenue'|'expenses'`) + `activeTab`/`onTabChange`, `onLoadMore`.
- **Data row** is a projection of the **canonical `Transaction`** (defined in Transactions spec 107 §4); the `account-history` preset uses `{ id, date, status, type, receipt, amount }`, the `spending` preset uses `{ id, name, shopName, category, categoryIcon, date, paymentMethod, direction, amount }`. Both select from the one canonical entity — no competing field list here.
- **Distinct from §2.4 `TransactionList`** — that is the compact **list-row** preview (Overview); this is the full **table**. Both are projections of the same `transaction` table; not duplication.
- **State:** Load More appends the next page (client-triggered server fetch); tab change re-queries server-side (resets pagination — see Transactions 107).
- **Used by:** Account Details (106, `account-history`), Transactions (107, `spending` + tabs).

---

### 2.12 BillsTable
- **What:** the full "Upcoming Bills" table (Bills screen) — columns **Due Date** (date chip month/day) · **Logo** (merchant mark) · **Item Description** (title `"{merchant} - {plan}"` + description paragraph) · **Last Charge** (date) · **Amount** (boxed).
- **Composition:** `WidgetCard` + `<table>` (header row + bill rows); merchant logo via `Icon`/image.
- **Data:** `Bill[] = { id, dueDate, merchantName, merchantLogo?, planName, description, lastChargeDate, amount: Money }`. → **bills** domain (`list()`). The Item Description title is `merchantName + planName`.
- **Distinct from §2.3 `BillList`** — same `Bill` entity, full tabular presentation (adds the description column + header row).
- **Used by:** Bills (108).

### 2.13 CategoryBreakdownCard (expanded)
- **What:** the **expanded** category card (Expenses screen): a summary header (category icon, name, total amount, % change vs last month with colored arrow) **plus** a list of that category's line items below (name, amount, date).
- **Composition:** `WidgetCard` + summary header (reuses the §2.6 tile layout / `StatCard`) + line-item rows.
- **Data:** one `CategorySpend` **including** `items: CategoryLineItem[]` (`{ name, amount: Money, date }`).
- **Distinct from §2.6 `CategoryCard`** — same `CategorySpend` entity; this renders the header **and** the items; the compact tile renders header only.
- **Used by:** Expenses (109 grid of expanded cards).

### 2.14 SavingSummaryChart (line/area)
- **What:** "Saving Summary" **line/area** chart — current period vs same period last month, over a date range; month dropdown + legend ("This month" / "Same period last month").
- **Composition:** `WidgetCard` (header + month dropdown) + line/area chart (client, charting lib) + legend.
- **Data:** `{ current: Point[], previous: Point[], unit: Money, range: DateRange }` with `Point = { label, value }`. → **savings** query (derived; goals/transactions domain). Y-axis is the same non-linear/banded scale family as §2.5.
- **Distinct from §2.5 `StatisticsChart`** — that's a comparison **bar** chart; this is a **line/area** trend.
- **Used by:** Goals (110).

### 2.15 CategoryGoalCard
- **What:** a per-category **budget goal** tile (Goals "Expenses Goals by Category" grid): category icon + name, goal amount, **Adjust** (pencil) button.
- **Composition:** `WidgetCard` + icon + amount + `Button` (Adjust → opens `GoalEditModal` `target-only`).
- **Data:** `CategoryGoal = { categoryKey, category, icon, targetAmount: Money }` (`categoryKey` = stable id; `category`/`icon` = display). → **goals** domain (`getCategoryGoals`). Adjust round-trips `categoryKey`.
- **Note:** distinct from §2.6 `CategoryCard` (which shows actual *spend* + % change); this shows the *budget target* + an Adjust action.
- **Used by:** Goals (110).

### 2.16 GoalEditModal
- **What:** the reusable Adjust-Goal modal. Variants: **`target-and-present`** (Target Amounts + Present Amounts + Save — savings goal) and **`target-only`** (Target Amounts + Save — category budget goal).
- **Composition:** foundation `Modal` + one or two currency `Input`s + `Button` (primary, Save) + close (X).
- **Props:** `variant`, initial values, `onSave(values)`. Validation: amounts required, numeric, non-negative.
- **Used by:** Overview (104.1, `target-and-present`), Goals savings (110.1, `target-and-present`), Goals category (110.2, `target-only`).

### 2.17 AvatarUpload
- **What:** the "Your Profile Picture" dashed dropzone (Settings Account tab): an upload affordance ("Upload your photo") that previews the selected/current avatar.
- **Composition:** `WidgetCard`/bordered dropzone + file input (client) + preview image.
- **Data/props:** current `avatarUrl?`; emits `onSelect(file)`. Presentational; the screen wires upload to the profile action/storage.
- **Used by:** Settings (111 Account tab).

### 2.18 Tabs (shared control)
- **Defined in the foundation spec** (`components/ui/tabs.tsx`, Design-System Foundation §5 Tier 1) — **not** a catalog widget. Listed here only to record its consumers.
- **What:** the underline tab control for switching in-page views (Account / Security; All / Revenue / Expenses).
- **Used by:** Settings (111/112), `TransactionList` (§2.4), `TransactionTable` (§2.11).

## 3. Charts — shared concern

Several widgets (GoalGauge, StatisticsChart, SavingSummaryChart, plus possible donut charts on other screens) need a **charting library**. Constraints: React 19 / Next 16 compatible, SSR-safe (rendered in `"use client"` islands), themeable to our tokens.

- **Recommendation:** **Recharts** (mature, composable, widely used, works as client islands). Alternatives: `visx` (more control, more code), Tremor (dashboard-oriented). **Decision to confirm before implementing chart widgets** — flagged in §6.
- All chart widgets are `"use client"`; the page passes already-shaped, already-authorized data as props (no fetching in the chart).

---

## 4. Data flow (recap)

```
Server Component (screen)  ──calls──>  domain DAL (authz)  ──returns typed data──>  passes props to  ──>  Widget (presentational)
                                                                                                          └─ client leaf for interactivity (tabs/carousel/chart)
```

No widget imports the DB or DAL. Money is the shared `Money` type (minor units), formatted at the edge via `formatMoney` — both defined in `lib/money.ts` (see Data Layer spec §6.1).

**Shared `Period` type** (used by GoalGauge, StatisticsChart, CategoryCard) — typed, not a bare string, to avoid format drift: `type Period = { month: number; year: number }` (rendered as "May, 2023"). Defined in `lib/period.ts` (alongside `lib/money.ts`). Canonical home — do not redefine elsewhere.

**Shared `DateRange` type** (SavingSummaryChart range; the savings-card "01 May ~ 31 May" selector): `type DateRange = { from: Date; to: Date }`. Also in `lib/period.ts`. Typed — not a bare string.

---

## 5. Acceptance criteria

1. `WidgetCard` and each widget in §2 exist as typed, presentational components (no data fetching inside).
2. Each widget renders from props matching its documented data shape and uses foundation components/tokens (no raw hex).
3. Interactive widgets (TransactionList tabs, CreditCardCarousel, charts, dropdowns) are `"use client"` leaves; the rest are server-renderable.
4. A charting library is selected (§3) and chart widgets render gauge + bar from props.
5. Widgets appear in a gallery/preview (per foundation spec) in representative states.
6. `Money` values format via a single shared helper.

---

## 6. Open decisions / notes

- **Charting library:** confirm **Recharts** (vs visx/Tremor) before building GoalGauge/StatisticsChart. Quick research/decision step.
- **Widget data shapes** here are the *contract*; the matching DAL return types are finalized in each domain spec written just-in-time. Domains with **tables:** transactions, accounts, bills, goals, (+ a categories reference). **Derived query modules (no own table):** statistics (weekly comparison) and expense-category breakdown — both computed over the transactions domain.
- Additional widgets surfaced by later screens (e.g. line/donut charts, account-detail panels) are appended to this catalog as they appear, keeping reuse centralized.
