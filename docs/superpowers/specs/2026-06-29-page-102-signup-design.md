# Page 102 — Signup — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `102. Signup` · PNG reference: `layers/register.png`
**Depends on:**
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — components/tokens.
- [Login spec](./2026-06-29-page-101-login-design.md) — shares the `(auth)` layout, Better Auth wiring, and patterns.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — Server Action + DAL contract.
- [Data Layer spec](./2026-06-29-data-layer-orm-design.md) — Better Auth `user` table.

---

## 1. Purpose

The account-creation entry point. Lets a new user register with name + email + password, or sign up with Google, accept the terms of service, and routes back to sign-in for returning users. On success the user is authenticated and lands in the app.

---

## 2. Layout (from `layers/register.png`)

Single centered column on `surface-subtle` (`#F3F3F3`), same `(auth)` layout and width as Login.

Top → bottom:

1. **Brand logo** — "FINEbank.IO" wordmark (`primary`), centered.
2. **Heading** — "Create an account" (`h1`/display weight), centered.
3. **Name** — label + text input, placeholder `Tanzir Rahman`.
4. **Email Address** — label + email input, placeholder `hello@example.com`.
5. **Password** — label + password input with show/hide eye toggle.
6. **Terms line** — "By continuing, you agree to our **terms of service**." ("terms of service" is a `primary` link).
7. **Sign up** — full-width `primary` button.
8. **"or sign up with"** — centered divider.
9. **Continue with Google** — full-width `google` button.
10. **"Already have an account? Sign in here"** — centered; "Sign in here" is a `primary` link.

### Component mapping (foundation spec)

| Region | Component | Variant/props |
|--------|-----------|---------------|
| Logo | `Logo` | full wordmark |
| Heading | text | display/h1 |
| Name | `Input` | `type=text`, label, placeholder |
| Email | `Input` | `type=email`, label, placeholder |
| Password | `Input` | `type=password` (show/hide toggle) |
| Terms of service | link | `primary` text link → `/terms` |
| Sign up | `Button` | `variant=primary`, `fullWidth`, `loading` on submit |
| Divider | (page-local) | "or sign up with" rule (shared with Login's divider) |
| Continue with Google | `Button` | `variant=google`, `fullWidth` |
| Sign in here | link | `primary` text link → `/login` |

Reuses the Login screen's component set; the only new field type is the plain text **Name** input. No new reusable components required.

---

## 3. Routing

- Route: **`/signup`** (`app/(auth)/signup/page.tsx`, shared `(auth)` layout with Login/Forgot Password).
- **terms of service** → `/terms` (static page; content TBD — placeholder route acceptable for now).
- **Sign in here** → `/login` (page 101).
- **On successful signup** → `/` (Overview, page 104); honor a `callbackUrl` if present.
- Authenticated users hitting `/signup` are redirected to `/`.

---

## 4. Auth behavior (Better Auth)

### 4.1 Email/password signup
1. Client validates (see §5), sets Sign up button to `loading`.
2. Calls Better Auth email/password **sign-up** with `name`, `email`, `password`.
3. Better Auth creates the `user` row (and `account`), then establishes a **database session** (auto sign-in) per the data-layer/login model.
4. On success → redirect to `callbackUrl` or `/`.
5. On failure → inline error, clear `loading`.

### 4.2 Duplicate email
- If the email already exists, show a clear inline error: "An account with this email already exists" with a path to `/login` (the "Sign in here" link already serves this).

### 4.3 Email verification (deferred decision)
- The Figma flow shows **no verification step**, so the default is **auto-signed-in on signup** (no email-verification gate).
- Better Auth's `requireEmailVerification` can be enabled later without UI changes to this screen (it would add a verify-email interstitial). Flagged in §10.

### 4.4 Continue with Google
- Triggers Better Auth Google OAuth; first-time Google users are provisioned a `user` automatically; same redirect rules as §4.1.

### 4.5 Terms acceptance
- The design states acceptance is implicit by continuing ("By continuing, you agree…") — there is **no checkbox**. Submitting the form constitutes acceptance; the terms link is informational.

---

## 5. Validation & error states

- **Name:** required; non-empty after trim; reasonable max length.
- **Email:** required; valid email format. Invalid → input `error` state + helper text.
- **Password:** required; **minimum strength enforced here** (unlike Login) — e.g. minimum length (≥8) per Better Auth's password policy. Show requirement as helper text; violations as `error`.
- **Form-level error:** duplicate email / server error rendered with `expense` color near the button.
- **Loading:** Sign up + Google buttons disable + show loading; prevent double-submit.
- Validation on submit; field errors may clear on change.

---

## 6. State

Local component state only:
- `name`, `email`, `password` field values.
- `showPassword` (password input internal).
- `isSubmitting`, `formError`.

No global state; session established by Better Auth on success.

---

## 7. Accessibility & responsive

- All inputs have associated `<label>`s; password toggle is a labeled button (`aria-label`, `aria-pressed`).
- "terms of service" and "Sign in here" are real links, keyboard-focusable.
- Heading is a single `<h1>`.
- Visible focus rings; form submits on Enter; errors linked via `aria-describedby`.
- Same responsive behavior as Login: centered column → full-width with padding on small screens; inputs/buttons full-width.

---

## 8. Acceptance criteria

1. `/signup` renders the screen matching `layers/register.png` (logo, heading, name, email, password+toggle, terms line, Sign up, divider, Google, sign-in link) using foundation components/tokens.
2. Valid name/email/password submit creates the account via Better Auth, establishes a session, and redirects to `/` (or `callbackUrl`).
3. Duplicate email shows a clear inline error pointing to sign-in.
4. Password below the minimum policy is rejected client-side with helper text.
5. "Continue with Google" completes OAuth and establishes a session (provisioning a new user if needed).
6. "Sign in here" → `/login`; "terms of service" → `/terms`.
7. An already-authenticated user visiting `/signup` is redirected to `/`.
8. Password show/hide toggle works and is accessible.
9. Submit disabled / shows loading during the request; no double-submit.

---

## 9. Testing

- **Component (Vitest + RTL):** renders all regions; show/hide toggle; client-side validation (name/email/password policy); submit disabled while loading; inline error on failed signup (mocked auth client).
- **Auth integration (deferred to backend plan):** real Better Auth signup, duplicate-email handling, auto-session, Google provisioning, redirect-when-authenticated.

---

## 10. Open questions / notes

- **Email verification:** default off (auto sign-in) to match the Figma flow; revisit if a verification step is desired (Better Auth `requireEmailVerification`).
- **Terms of service page** (`/terms`) content is out of scope here — placeholder route until a content/legal pass.
- **Password policy** exact rules (length/complexity) to be finalized with Better Auth config in the auth implementation plan; this spec requires *a* minimum (≥8) enforced.
- Shared `(auth)` layout finalized once Forgot Password (103) is spec'd.
