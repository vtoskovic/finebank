# Page 106 — Account Details — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `106. Account Details` · PNG: `layers/account-details.png`
**Route:** `/balances/[id]` — drill-down from a Balances (105) "Details" button.
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Balances nav stays active).
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `AccountDetailCard` (§2.10), `TransactionTable` (§2.11), `Modal`.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL reads; edit/remove via Server Actions.
- [Balances spec](./2026-06-29-page-105-balances-design.md) — parent screen; same accounts domain.

---

## 1. Purpose

Shows the full detail of one account (bank, type, balance, branch, masked number) with manage actions (edit, remove), plus that account's paginated transaction history.

---

## 2. Layout (from `layers/account-details.png`)

Inside the shell content region:

1. **Heading** — "Account Details".
2. **`AccountDetailCard`** — labeled fields: Bank Name (`AB Bank Ltd.`), Account Type (`Checking`), Balance (`$25,056.00`), Branch Name (`Park Street Branch`), Account Number (`133 456 886 8****`, masked). Actions: **Edit Details** (`primary`) + **Remove** (link).
3. **Heading** — "Transactions History".
4. **`TransactionTable`** — columns Date · Status · Transaction Type · Receipt · Amount; rows (e.g. `17 Apr 2023 · Complete · Credit · 8C52d5DKDJ5 · $160.00`); **Load More** button.

Responsive: the field grid collapses to fewer columns; the table scrolls horizontally within its card on small screens (no page-level horizontal overflow).

### Widget → data / action source

| Element | Catalog component | Domain function |
|---------|-------------------|-----------------|
| Detail card | `AccountDetailCard` | `accounts.getAccountById(id)` → `BankAccountDetail` |
| Edit Details | `Button` → modal | `accounts.updateAccount(id, input)` (Server Action) |
| Remove | link → confirm | `accounts.removeAccount(id)` (Server Action) |
| Transactions History | `TransactionTable` | `transactions.getByAccount(accountId, { cursor, limit })` |
| Load More | `Button` | next page of `transactions.getByAccount` |

---

## 3. Data flow

Server Component (`app/(dashboard)/balances/[id]/page.tsx`). It reads `accounts.getAccountById(id)` and the first page of `transactions.getByAccount(id, …)` — both auth + ownership scoped in the DAL (the `id` is verified to belong to the current user; a foreign `id` 404s, not leaks). Initial render is server-side. **Load More** and the Edit/Remove modals are `"use client"` leaves; Load More fetches subsequent pages via a server action/route.

---

## 4. Interactions

- **Edit Details** → opens an **Edit-Account `Modal`** (prefilled), then `accounts.updateAccount(id, input)`; on success revalidate this route (and `/balances`, `/`).
  - ⚠️ **No edit form in the Figma kit** — design a modal with the editable `BankAccount`/detail fields (bank, type, branch, etc.). Shared with the Balances "Add Account" form design. Tracked in §8.
- **Remove** → confirmation `Modal` → `accounts.removeAccount(id)`; on success navigate back to `/balances` (revalidate `/balances`, `/`).
- **Load More** → appends the next page of history rows; hides when `hasMore` is false; shows a loading state while fetching.

---

## 5. Domain data contract (extends accounts + transactions)

**accounts:**
- `getAccountById(id)` → `BankAccountDetail = BankAccount & { branchName: string }` — full (unmasked-where-allowed) detail; **account number returned masked only**; ownership-verified.
- `updateAccount(id, input)` (Server Action) — ownership-verified.
- `removeAccount(id)` (Server Action) — defined in Balances; reused.

**transactions:**
- `getByAccount(accountId, { cursor?, limit })` → `{ rows, hasMore, nextCursor? }` — **same paginated shape as `transactions.list`** (107). `rows` is the `account-history` projection of the canonical `Transaction` (107 §4): `{ id, date, status, type: 'Credit'|'Debit', receipt, amount: Money }`. Ownership-verified (account belongs to current user). Cursor-based pagination for stable Load More.

The transactions domain spec (just-in-time) defines the `transaction` table; this is the **tabular** projection of it (status/type/receipt). The Overview list projection (§2.4) reads the same table with different fields.

---

## 6. Accessibility & responsive

- "Account Details" / "Transactions History" are headings; the table uses real `<table>` semantics (`<th>` column headers, scope).
- Edit/Remove are buttons opening accessible modals (focus-trap, Escape); Load More is a button announcing new rows (`aria-live` region or focus management).
- Field grid + table responsive; table scrolls inside its card; no page horizontal overflow.

---

## 7. Acceptance criteria

1. `/balances/[id]` (Balances nav active) renders the detail card + transactions table matching `layers/account-details.png`, using `AccountDetailCard` / `TransactionTable` + tokens.
2. Detail + first history page load server-side via the DAL, ownership-verified; a foreign/invalid `id` 404s (no data leak / IDOR).
3. **Edit Details** opens a prefilled modal and persists via `updateAccount`; **Remove** confirms, deletes, and returns to `/balances`.
4. **Load More** fetches and appends the next page; disappears when no more rows.
5. Account number renders masked; full number never sent to the client.
6. Amounts via shared `Money`/`formatMoney`; table is semantic; layout responsive.

---

## 8. Open questions / notes

- **Edit-Account form** is not in the kit → design a modal (reuse the Balances add-account form design). One shared account-form design covers both Add (105) and Edit (106).
- **Status values** beyond "Complete" (e.g. Pending/Failed) and **type** values (Credit/Debit) to be enumerated in the transactions domain spec.
- **Receipt** is an opaque transaction reference string (display + maybe copy); no behavior beyond display in this screen.
- Pagination is **cursor-based** for stable Load More; confirmed in the transactions domain spec.
