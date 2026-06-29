# Finebank Pages — Overall Spec (Index)

**Date:** 2026-06-29
**Status:** Index / umbrella spec — individual per-page specs to follow
**Depends on:** [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — every page composes components defined there.
**PNG references:** `layers/` directory (15 exported screens).

---

## Purpose

Defines the **canonical screen order** for the Finebank dashboard and maps each Figma layer / page to its exported PNG. Each screen below gets its own detailed spec in a follow-up document; this file is the index that fixes ordering, grouping, and naming so the per-page specs stay consistent.

---

## Screen order & PNG mapping

Order is taken from the Figma Layers panel. Screens numbered with a decimal (`.1`, `.2`) are **variants/states of the preceding screen**, not separate destinations.

| Order | # | Page | PNG file | Notes |
|------:|------|------|----------|-------|
| 1 | — | Welcome Page | _(none exported)_ | **Dropped — out of scope (decided 2026-06-29).** Kit marketing/cover page, not an app screen. Unauthenticated → `/login`; authenticated → Overview. No spec. |
| 2 | 101 | Login | `login.png` | Auth |
| 3 | 102 | Signup | `register.png` | Auth |
| 4 | 103 | Forgot Password | `forgot-password.png` | Auth |
| 4b | 103b | Reset Password (set new password) | _(designed — not in kit)_ | Destination of the reset email link; designed to match `(auth)` style |
| 5 | 104 | Overview | `overview.png` | Main dashboard |
| 6 | 104.1 | Overview (variant) | `overview1.png` | State/variant of 104 |
| 7 | 105 | Balances | `balances.png` | |
| 8 | 106 | Account Details | `account-details.png` | |
| 9 | 107 | Transactions | `transactions.png` | |
| 10 | 108 | Bills | `bills.png` | |
| 11 | 109 | Expenses | `expenses.png` | |
| 12 | 110 | Goals | `goals.png` | |
| 13 | 110.1 | Goals (variant) | `goals1.png` | State/variant of 110 |
| 14 | 110.2 | Goals (variant) | `goals2.png` | State/variant of 110 |
| 15 | 111 | Settings | `settings.png` | |
| 16 | 112 | Settings (variant) | `settings-security.png` | Security tab — **covered by the 111 Settings spec** (`page-111-settings`), as a tab/state |

**Counts:** 16 layer entries · 15 exported PNGs (Welcome Page not exported).

---

## Logical grouping

- **Auth flow:** 101 Login · 102 Signup · 103 Forgot Password · 103b Reset Password. (Welcome Page dropped — see row 1.)
- **Dashboard / app shell** (sidebar nav, per the foundation spec): 104 Overview · 105 Balances · 106 Account Details · 107 Transactions · 108 Bills · 109 Expenses · 110 Goals · 111 Settings.
- **Variants/states** (same screen, different state — likely modal open, filled data, or tab switch): 104.1, 110.1, 110.2, 112.

---

## Notes to verify during per-page specs

- ~~**Identical file sizes:** `overview.png`, `overview1.png`, and `balances.png` are all 417,372 bytes.~~ ✅ **Resolved 2026-06-29** — `overview1.png` (372,738 B) and `balances.png` (284,131 B) re-exported; all three are now distinct.
- **Variant semantics:** decide per screen whether `.1`/`.2` are distinct routes, tab states, or modal overlays. This affects whether a variant needs its own spec section or folds into the parent.
- ~~**Welcome Page:** resolve whether it needs a screen at all.~~ ✅ **Resolved 2026-06-29 — dropped** (marketing cover, not an app screen).

---

## Process for per-page specs

For each screen, in order:
1. Read its PNG from `layers/`.
2. Write `docs/superpowers/specs/2026-06-29-page-<NNN>-<name>-design.md`.
3. Each page spec: layout/regions, which foundation components it composes, any page-specific components, data/state needs, and responsive behavior.
4. Fold variant screens (`.1`/`.2`) into their parent page's spec as state sections unless they prove to be distinct routes.
