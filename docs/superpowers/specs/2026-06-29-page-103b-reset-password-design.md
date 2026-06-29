# Page 103b — Reset Password (set new password) — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `103b. Reset Password` — **not in the Figma kit; designed to match the `(auth)` visual language.**
**Depends on:**
- [Forgot Password spec](./2026-06-29-page-103-forgot-password-design.md) — this screen is the destination of its emailed reset link.
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — components/tokens.
- [Login spec](./2026-06-29-page-101-login-design.md) — shares `(auth)` layout & Better Auth wiring.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — Server Action contract.

> No PNG exists for this screen. It is designed to be visually consistent with Forgot Password (centered column, logo, heading, subtext, inputs, full-width primary button, back-to-login link).

---

## 1. Purpose

The destination of the password-reset email link. The user sets a new password (entered twice for confirmation), the reset token is validated, the password is updated, and the user is sent to `/login` to sign in — **not** auto-logged-in (per OWASP guidance and the Forgot Password spec).

---

## 2. Layout (designed, `(auth)` style)

Single centered column on `surface-subtle` (`#F3F3F3`), same layout/width as the other auth screens.

Top → bottom:

1. **Brand logo** — "FINEbank.IO" wordmark (`primary`), centered.
2. **Heading** — "Reset Password" (`h1`/display), centered.
3. **Subtext** — "Enter a new password for your account." (`text-muted`), centered.
4. **New Password** — label + password input with show/hide eye toggle; helper text shows the password policy.
5. **Confirm Password** — label + password input with show/hide eye toggle.
6. **Reset Password** — full-width `primary` button (submits).
7. **"Back to login"** — centered text link → `/login`.

### Component mapping (foundation spec)

| Region | Component | Variant/props |
|--------|-----------|---------------|
| Logo | `Logo` | full wordmark |
| Heading | text | display/h1 |
| Subtext | text | muted |
| New Password | `Input` | `type=password` (show/hide), helper text |
| Confirm Password | `Input` | `type=password` (show/hide) |
| Reset Password | `Button` | `variant=primary`, `fullWidth`, `loading` |
| Back to login | link | text link → `/login` |

Reuses existing components; no new ones required.

---

## 3. Routing & token handling

- Route: **`/reset-password`** (`app/(auth)/reset-password/page.tsx`, shared `(auth)` layout).
- The reset **token** arrives as a query param: `/reset-password?token=…`.
- **On load, validate the token's presence.** If missing/empty → show the invalid-token state (§5) rather than the form.
- **Back to login** → `/login`.
- **On successful reset** → redirect to `/login` with a brief success indicator (e.g. `?reset=success` the login screen can surface) — no auto-login.

---

## 4. Behavior (Better Auth)

1. User enters New + Confirm password; client validates (see §5).
2. Server Action calls Better Auth `resetPassword({ token, newPassword })`.
3. Better Auth validates the token (exists, not expired, not used), updates the password, and invalidates the token (single-use).
4. **Recommended:** invalidate the user's existing sessions on password change (DB sessions → immediate) so any compromised session is killed.
5. On success → redirect to `/login`. On failure (expired/used/invalid token) → invalid-token state (§5).

---

## 5. Validation & error states

- **New Password:** required; meets the password policy (≥8 chars, matching Signup's policy — finalized in auth implementation plan). Violations → input `error` + helper text.
- **Confirm Password:** required; must **match** New Password → otherwise `error` ("Passwords don't match").
- **Invalid / expired / used token:** show a clear state — heading "Reset link expired or invalid" + a button/link to **request a new link** (`/forgot-password`). Do not render the password form in this state.
- **Loading:** Reset Password button disables + shows loading; prevent double-submit.
- **Server/unexpected error:** generic message; no internal leakage.

---

## 6. State

Local component state only:
- `newPassword`, `confirmPassword`.
- `showNew`, `showConfirm` (per-input internal).
- `isSubmitting`, `formError`.
- `tokenInvalid` (drives the invalid-token view).

No global state.

---

## 7. Accessibility & responsive

- Both inputs have associated `<label>`s; show/hide toggles are labeled buttons (`aria-label`, `aria-pressed`).
- Heading is a single `<h1>`; password-policy helper text linked via `aria-describedby`.
- Visible focus rings; form submits on Enter; "Back to login" / "request a new link" are real links.
- Same responsive behavior as the other auth screens.

---

## 8. Acceptance criteria

1. `/reset-password?token=…` renders the `(auth)`-style screen (logo, heading, subtext, new + confirm password with show/hide, Reset Password button, Back to login) using foundation components/tokens.
2. Missing/invalid/expired/used token shows the invalid-token state with a path to `/forgot-password` — not the form.
3. New password must satisfy the policy; Confirm must match New, enforced client-side.
4. Valid submit calls Better Auth `resetPassword`, updates the password, consumes the token (single-use), and redirects to `/login` (no auto-login).
5. Existing sessions are invalidated on successful reset (recommended).
6. Show/hide toggles work and are accessible; loading prevents double-submit.

---

## 9. Testing

- **Component (Vitest + RTL):** renders form; password-policy + match validation; show/hide toggles; invalid-token state renders when token absent; loading disables submit (mocked action).
- **Flow integration (deferred to backend plan):** `resetPassword` rejects expired/used/invalid tokens, updates password on valid token, single-use enforcement, session invalidation, redirect to `/login`.

---

## 10. Notes

- This screen completes the email reset flow defined in the Forgot Password spec.
- Password-policy specifics shared with Signup; finalized once in the auth implementation plan.
- Added to the Pages Overview as `103b` (a designed screen, not from the kit).
