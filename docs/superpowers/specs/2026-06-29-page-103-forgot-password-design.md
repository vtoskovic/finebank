# Page 103 — Forgot Password — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `103. Forgot Password` · PNG reference: `layers/forgot-password.png`
**Depends on:**
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — components/tokens.
- [Login spec](./2026-06-29-page-101-login-design.md) / [Signup spec](./2026-06-29-page-102-signup-design.md) — shares the `(auth)` layout and Better Auth wiring.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — Server Action + rate-limiting + DAL contract.

**Reset channel:** **Emailed reset link** (matches the Figma design and is the OWASP-recommended standard). SMS is documented as an optional future enhancement in §11, not part of this screen.

---

## 1. Purpose

Lets a user who forgot their password request a reset. They enter their email; if an account exists, a single-use, time-limited reset link is emailed. The screen confirms the request without revealing whether the email is registered (anti-enumeration), and offers a route back to login.

---

## 2. Layout (from `layers/forgot-password.png`)

Single centered column on `surface-subtle` (`#F3F3F3`), same `(auth)` layout/width as Login & Signup.

Top → bottom:

1. **Brand logo** — "FINEbank.IO" wordmark (`primary`), centered.
2. **Heading** — "Forgot Password?" (`h1`/display), centered.
3. **Subtext** — "Enter your email address to get the password reset link." (`text-muted`), centered.
4. **Email Address** — label + email input, placeholder `hello@example.com`.
5. **Password Reset** — full-width `primary` button (submits the request).
6. **"Back to login"** — centered text link (`text-muted`/`primary` on hover) → `/login`.

### Component mapping (foundation spec)

| Region | Component | Variant/props |
|--------|-----------|---------------|
| Logo | `Logo` | full wordmark |
| Heading | text | display/h1 |
| Subtext | text | `small`/`body`, muted |
| Email | `Input` | `type=email`, label, placeholder |
| Password Reset | `Button` | `variant=primary`, `fullWidth`, `loading` on submit |
| Back to login | link | text link → `/login` |

Reuses existing components; no new ones required.

---

## 3. Routing

- Route: **`/forgot-password`** (`app/(auth)/forgot-password/page.tsx`, shared `(auth)` layout).
- **Back to login** → `/login` (page 101).
- **Reset link in the email** → `/reset-password?token=…` — the **set-new-password** screen.
  - ⚠️ This second screen is **not in the Figma kit** (the kit has Forgot Password but no Reset Password page). It must be designed to match the `(auth)` visual language: two password fields (new + confirm, each with show/hide), a submit button, validation. Tracked as a dependency in §11.

---

## 4. Flow & behavior (Better Auth)

This screen is the **request** step. The full flow:

1. **Request (this screen):** user submits email → Server Action calls Better Auth `forgetPassword({ email, redirectTo: "/reset-password" })`.
2. Better Auth generates a reset token, stores it, and invokes the configured `sendResetPassword` callback to **email the link**.
3. **Set new password (`/reset-password`):** user opens the emailed link, enters a new password → Better Auth `resetPassword({ token, newPassword })` validates the token and updates the password.
4. **Done:** user is redirected to `/login` to sign in with the new password (**not** auto-logged-in — see §5).

### Email delivery
Better Auth's `sendResetPassword` needs an email transport. Recommend **Resend** (or any SMTP/provider) wired in `lib/auth.ts`; the actual provider/credentials are an implementation-plan detail. Email template includes the reset link and the link's expiry.

---

## 5. Security (industry standard — OWASP-aligned)

These are requirements, mostly satisfied by Better Auth's built-in reset but called out explicitly:

- **No account enumeration.** The screen shows the **same confirmation** and responds in a **consistent time** whether or not the email is registered. Never reveal existence of an account here.
- **Token quality.** Cryptographically random, non-PII reset token.
- **Token storage.** Store only a **hash** of the token (never the raw token) with user id + expiry. (Better Auth handles this.)
- **Short expiry.** Reset link valid **≤ 1 hour** (recommend ~30 min). Single-use; invalidated/deleted after a successful reset.
- **Rate limiting.** Throttle requests per email/IP to prevent abuse and email-bombing (per Backend Architecture spec).
- **No auto-login after reset.** On success, redirect to `/login` and require sign-in — reduces session/handling risk.
- **Invalidate sessions** on password change (optional but recommended for a financial app): existing sessions can be revoked so a compromised session can't persist (DB sessions make this immediate).
- Reset action runs server-side (Server Action) with validation; generic error messaging, no internal leakage.

---

## 6. State

Local component state only on this screen:
- `email` field value.
- `isSubmitting`.
- `submitted` (post-submit confirmation state).
- `fieldError` (email format).

No global state.

### Post-submit confirmation
After submit, show a neutral confirmation — e.g. "If an account exists for that email, we've sent a reset link." (Phrased to avoid enumeration.) Keep the user on-screen with the message, or swap the form for the confirmation; either is acceptable as long as the message is enumeration-safe.

---

## 7. Validation & error states

- **Email:** required; valid format → otherwise input `error` + helper text.
- **Loading:** Password Reset button disables + shows loading; prevent double-submit.
- **Server/unexpected error:** generic "Something went wrong, please try again." Do **not** distinguish "email not found."

---

## 8. Accessibility & responsive

- Email input has an associated `<label>`; heading is a single `<h1>`; subtext is plain text.
- "Back to login" is a real link, keyboard-focusable; visible focus rings.
- Form submits on Enter; errors/confirmation linked via `aria-describedby` / live region (`aria-live` for the confirmation message).
- Same responsive behavior as the other auth screens.

---

## 9. Acceptance criteria

1. `/forgot-password` renders to match `layers/forgot-password.png` (logo, heading, subtext, email, Password Reset button, Back to login) using foundation components/tokens.
2. Submitting a valid email triggers Better Auth `forgetPassword` and sends a reset email (when an account exists).
3. The response is **enumeration-safe**: identical confirmation + consistent timing regardless of account existence.
4. Reset links are single-use, hashed at rest, and expire within ≤1 hour.
5. The endpoint is rate-limited.
6. "Back to login" → `/login`.
7. After a successful reset on `/reset-password`, the user is redirected to `/login` (no auto-login).
8. Email format validated client-side; loading state prevents double-submit.

---

## 10. Testing

- **Component (Vitest + RTL):** renders all regions; email validation; loading disables submit; enumeration-safe confirmation message shown after submit (mocked action).
- **Flow integration (deferred to backend plan):** `forgetPassword` issues a hashed, expiring, single-use token; `resetPassword` consumes it and rejects expired/used tokens; rate limiting; consistent-time responses; sessions optionally invalidated on reset.

---

## 11. Open questions / notes

- **Reset Password (`/reset-password`) screen is missing from the Figma kit** and must be designed in the `(auth)` style (new + confirm password, show/hide, validation). Needs its own mini-spec or a section added before implementation.
- **Email provider** (Resend/SMTP) selection + templates: implementation-plan detail.
- **SMS — optional future enhancement (researched, not in this design):** the current screen is email-only. If SMS-based recovery or **SMS OTP 2FA** is desired later for this financial app, recommended providers (2026): **Vonage Verify** (best-in-class OTP/fraud detection), **Plivo** (Twilio-compatible API, easy migration), **Telnyx/Bandwidth** (~25–40% cheaper). This would require **new UI not present in the kit** (phone capture + OTP entry — the foundation spec already includes phone + OTP input components) and a separate spec. **Decision pending from the user.**
