# Domain — Accounts — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Type:** Backend / domain spec — defines the `bank_account` table, the accounts DAL + Server Actions, and the shared add/edit account form.
**Depends on:**
- [Data Layer spec](./2026-06-29-data-layer-orm-design.md) — Drizzle/Postgres, `Money` (§6.1), migrations.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL (server-only, auth+ownership), Server Actions.
- [Transactions domain spec](./2026-06-29-domain-transactions-design.md) — `transaction.account_id` references this table.
**Consumed by:** Overview (104, total balance + carousel), Balances (105, grid + CRUD), Account Details (106, detail + history).

> Canonical owner of the `BankAccount` entity (catalog §2.1). Named `BankAccount` to avoid colliding with Better Auth's `account` table (OAuth links) and the `CreditCard` foundation component.

---

## 1. Purpose

Persist the user's financial accounts (credit card, checking, savings, investment, loan, …) and expose read APIs (list, overview total, detail) plus management actions (add, update, remove). Account detail pairs with the transactions domain for per-account history.

---

## 2. Schema (Drizzle / Postgres)

### `bank_account`

| Column | Type | Notes |
|--------|------|-------|
| `id` | text PK | |
| `user_id` | text FK → `user.id` | **indexed**; every query scopes by this |
| `type` | text/enum | `credit_card` \| `checking` \| `savings` \| `investment` \| `loan` (extendable) |
| `bank_name` | text | e.g. "AB Bank Ltd." |
| `brand` | text nullable | card network/brand: `mastercard` \| `visa` \| … (nullable for non-card) |
| `branch_name` | text nullable | detail field (Account Details) |
| `account_number_mask` | text | **masked display** string (e.g. `133 456 886 8****`) — what the UI shows |
| `account_number_enc` | text nullable | full number **encrypted at rest** *only if* a full value is ever required; otherwise omit. The DAL **never** returns the full/decrypted number to the client |
| `balance_minor` | bigint | current balance, minor units (per `Money`) |
| `currency` | text | e.g. `USD` |
| `created_at` / `updated_at` | timestamptz | defaults `now()` |

Index: `(user_id)`. `transaction.account_id` → `bank_account.id`.

**Balance:** stored on the account as the current balance. (It *could* be derived/reconciled from the transactions ledger later; for now it is stored and authoritative. Flagged §9.)

---

## 3. Entity & projections

```ts
type BankAccount = {
  id: string
  type: string
  bankName: string
  brand?: string
  maskedNumber: string   // = account_number_mask
  balance: Money
}
type BankAccountDetail = BankAccount & { branchName: string }
```

The UI **only ever** receives `maskedNumber` — never the full number. `balance` always renders full via `formatMoney` (the only masked field is the number).

---

## 4. DAL functions (`db/dal/accounts.ts`, `server-only`)

All resolve the session and **scope by `user_id`**.

| Function | Signature | Notes |
|----------|-----------|-------|
| `getAccounts` | `() → BankAccount[]` | Balances grid |
| `getOverviewBalance` | `() → { totalBalance: Money, accountsLabel: string, cards: BankAccount[] }` | Overview; `totalBalance` = **sum of all account balances** (account-aggregate, independent of carousel selection); `accountsLabel` = "All Accounts" |
| `getAccountById` | `(id) → BankAccountDetail` | **ownership-verified**; foreign/invalid id → not found (404/throw), no leak |

### Server Actions (mutations — auth + ownership)

| Action | Signature | Notes |
|--------|-----------|-------|
| `addAccount` | `(input: AccountInput) → BankAccount` | creates for current user |
| `updateAccount` | `(id, input: Partial<AccountInput>) → BankAccount` | ownership-verified |
| `removeAccount` | `(id) → void` | ownership-verified; see §6 on transactions |

```ts
type AccountInput = {
  type: string; bankName: string; brand?: string; branchName?: string
  accountNumber: string        // server computes the mask (and encrypts if stored); never persisted/returned in clear to the client
  balance: Money               // opening/current balance
}
```

Mutations `revalidatePath('/balances')`, the specific `/balances/[id]`, and `/` (Overview total).

---

## 5. Shared add/edit account form

The add (Balances 105) and edit (Account Details 106) forms share **one** modal design — **owned by this domain's implementation plan** (per 105 §8). Fields map to `AccountInput`: account type, bank name, brand, branch name, account number, balance. Add → `addAccount`; Edit → `updateAccount(id, …)` prefilled. (The kit has no form design; design it once here.)

---

## 6. Security & data handling

- All functions session-verified, `user_id`-scoped; `getAccountById`/`updateAccount`/`removeAccount` ownership-verified (IDOR → 404/throw).
- **Account number:** the full number is never returned to the client; the DAL exposes only `maskedNumber`. If a full number must be stored, it is **encrypted at rest** and decrypted only server-side for a justified need (none in current screens) — default is to store the mask only.
- **Remove vs. history:** a `bank_account` is referenced by `transaction.account_id`. Removing an account with transactions must not orphan/silently drop ledger history. **Decision (recommended):** soft-delete the account (or block removal when transactions exist) rather than cascade-delete the ledger. Confirm in §9.

---

## 7. Validation & enums

- `type` ∈ the enumerated set; `bankName` required; `brand` optional/enumerated; `accountNumber` validated + masked server-side; `balance` integer minor units ≥ 0; currency required.

---

## 8. Testing

- **Schema/migration:** drizzle-kit migration for `bank_account`; CI drift check passes.
- **DAL (disposable Postgres):**
  - `getAccounts`/`getOverviewBalance` return only the current user's accounts; `totalBalance` equals the sum of balances.
  - **IDOR:** `getAccountById`/`updateAccount`/`removeAccount` on another user's account fail (404/throw), no leak.
  - Full account number is **never** present in any returned payload (only `maskedNumber`).
  - `addAccount`/`updateAccount`/`removeAccount` persist correctly and revalidate.
  - Remove behavior with existing transactions matches the §6 decision.

---

## 9. Acceptance criteria

1. `bank_account` table exists with the columns above + committed drizzle-kit migration; `transaction.account_id` FK resolves.
2. `getAccounts`, `getOverviewBalance` (summed total), `getAccountById` (ownership-verified) return the documented shapes; only `maskedNumber` leaves the server.
3. `addAccount`/`updateAccount`/`removeAccount` are ownership-scoped Server Actions that revalidate `/balances`, `/balances/[id]`, `/`.
4. The shared add/edit form (AccountInput) is designed once and wired to add+edit.
5. Tests in §8 pass, including IDOR and "full number never returned."

---

## 10. Open questions / notes

- **Remove-with-history behavior:** soft-delete vs block vs cascade — recommend soft-delete/block; confirm with product (financial history shouldn't vanish).
- **Balance source:** stored now; may later be derived/reconciled from the transactions ledger.
- **Account number storage:** default mask-only; full encrypted only if a real need appears.
- **Seed:** like transactions, accounts need a dev seed to populate the dashboard.
