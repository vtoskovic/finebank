# Page 105 — Balances — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `105. Balances` · PNG: `layers/balances.png`
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Balances = active nav).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `AccountSummaryCard` (§2.8), `AddAccountCard` (§2.9), `Modal`.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — reads via DAL; add/remove via Server Actions.
- [Overview spec](./2026-06-29-page-104-overview-design.md) — first seeded the **accounts** domain / `BankAccount` entity.

---

## 1. Purpose

Lists all of the user's financial accounts as cards (type, bank/brand, masked number, total), and lets them manage accounts: view details, remove, and add a new account.

---

## 2. Layout (from `layers/balances.png`)

Inside the shell content region, a heading **"Balances"** then a **responsive card grid** (3 columns on desktop):

- One **`AccountSummaryCard`** per account. PNG shows: Credit Card (Master Card), Checking (AB Bank Ltd · VISA), Savings (Brac Bank Ltd), Investment (AB Bank Ltd), Loan (City Bank Ltd) — *illustrative*; the grid renders whatever the accounts domain returns.
- A trailing **`AddAccountCard`** tile (Add Accounts button + Edit Accounts link).

Grid stacks to fewer columns / single column on smaller screens.

### Widget → data / action source

| Element | Catalog component | Domain function |
|---------|-------------------|-----------------|
| Account cards | `AccountSummaryCard` | `accounts.getAccounts()` → `BankAccount[]` |
| Remove (per card) | link → confirm | `accounts.removeAccount(id)` (Server Action) |
| Details (per card) | `Button` link | route → `/balances/[id]` (Account Details, 106) |
| Add Accounts | `AddAccountCard` button | opens Add-Account modal → `accounts.addAccount(input)` (Server Action) |
| Edit Accounts | text link | toggles the grid's edit affordance (see §4) |

---

## 3. Data flow

Balances is a Server Component (`app/(dashboard)/balances/page.tsx`). It calls `accounts.getAccounts()` (auth + user-scoped in the DAL) and renders the grid. Mutations (remove/add) are Server Actions that re-validate `/balances` (and `/` for the Overview balance) on success. Action triggers (Remove confirm, Add modal) are `"use client"` leaves.

---

## 4. Interactions

- **Details →** navigates to `/balances/[id]` (Account Details, 106).
- **Remove** → opens a **confirmation `Modal`** ("Remove this account?") before calling `accounts.removeAccount(id)`; on success the card disappears (revalidated). Confirmation prevents accidental destructive action on a financial record.
- **Add Accounts** → opens an **Add-Account `Modal`** form, then `accounts.addAccount(input)`.
  - ⚠️ **No add-account form exists in the Figma kit.** It must be designed in our style — fields inferred from `BankAccount`: account type, bank name, brand, account number, opening/total amount. Tracked in §8.
- **Edit Accounts** → enters an edit mode for the grid (e.g. reveals edit controls on each card). The kit shows the link but **no edit-mode design**; minimal interpretation: toggles visibility/affordance of edit/remove. Tracked in §8.

---

## 5. Domain data contract (extends the accounts domain seeded by Overview)

- `accounts.getAccounts()` → `BankAccount[]` = `{ id, type, bankName, brand, maskedNumber, balance: Money }[]`
- `accounts.getAccountById(id)` → `BankAccountDetail` (defined in the Account Details spec, 106)
- `accounts.addAccount(input)` (Server Action) → creates a `BankAccount` for the current user
- `accounts.removeAccount(id)` (Server Action) → deletes, **after verifying ownership** (IDOR-safe)

The accounts domain BE spec (written just-in-time) defines the `bank_account` table + these DAL functions/actions. `getOverviewBalance()` (Overview) and `getAccounts()` share the same entity/table.

---

## 6. Accessibility & responsive

- "Balances" is the page `<h1>`; each card has an accessible label (account type + bank).
- Remove is a button (opens confirm Modal); Details is a link; Add/Edit are buttons. All keyboard-focusable with visible focus rings.
- Confirmation + Add modals are focus-trapped, Escape-closable.
- Grid is responsive (3 → fewer columns → 1); no horizontal overflow.

---

## 7. Acceptance criteria

1. `/balances` (Balances nav active) renders the account grid + Add tile matching `layers/balances.png`, using `AccountSummaryCard` / `AddAccountCard` + tokens.
2. Cards show real, user-scoped accounts from `accounts.getAccounts()` (server-side via DAL).
3. **Details** routes to `/balances/[id]`; **Remove** confirms then deletes (ownership-verified) and revalidates; **Add** opens a form modal and creates an account.
4. Removing an account also updates the Overview total (revalidate `/`).
5. Amounts use the shared `Money`/`formatMoney`; no raw hex.
6. Layout responsive; modals accessible.

---

## 8. Open questions / notes

- **Add-Account form** is not in the kit → design one shared add/edit account modal (fields from `BankAccount`). **Owner:** the accounts implementation plan (shared with Account Details 106 "Edit Details"); design it once there.
- **Edit Accounts** mode is undesigned in the kit → **deferred from MVP** (minimal interpretation: toggle edit/remove affordances). Reflected as a deferral, not an acceptance criterion (§7); confirm with product before building.
- **Masked account number** is display-only; the full number is never returned to the client (DAL returns only the mask).
- Account Details (106) is the next screen and defines `getAccountById` detail payload + the `/balances/[id]` route.
