# Page 101 — Login — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `101. Login` · PNG reference: `layers/login.png`
**Depends on:**
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — composes its components/tokens.
- [Pages Overview spec](./2026-06-29-pages-overview-spec.md) — screen ordering & routing context.

**Auth basis:** Better Auth (self-hosted, TypeScript) with **database sessions** — chosen for instant revocation, which a financial app requires. Next.js 16.x (App Router, current stable as of June 2026).

---

## 1. Purpose

The credential + OAuth entry point to Finebank. Lets a returning user sign in with email/password or Google, optionally persist the session ("Keep me signed in"), and routes to password recovery and account creation.

---

## 2. Layout (from `layers/login.png`)

Single centered column on a light surface background (`surface-subtle` / `#F3F3F3`), max content width ~520px, vertically centered.

Top → bottom:

1. **Brand logo** — "FINEbank.IO" wordmark (`primary` teal), centered.
2. **Email Address** — label + email input, placeholder `johndoe@email.com`.
3. **Password** — label on the left, **"Forgot Password?"** link (`primary`) right-aligned on the same row; below it a password input with a show/hide eye toggle.
4. **"Keep me signed in"** — checkbox (checked state shown in design) + label.
5. **Login** — full-width `primary` button.
6. **"or sign in with"** — centered divider with rules on each side.
7. **Continue with Google** — full-width `google`/social button (light surface, Google mark + label).
8. **"Create an account"** — centered `primary` text link.

### Component mapping (foundation spec)

| Region | Component | Variant/props |
|--------|-----------|---------------|
| Logo | `Logo` | full wordmark |
| Email | `Input` | `type=email`, label, placeholder |
| Password | `Input` | `type=password` (show/hide toggle) |
| Forgot Password? | link | `primary` text link → `/forgot-password` |
| Keep me signed in | `Checkbox` | label, controlled |
| Login | `Button` | `variant=primary`, `fullWidth`, `loading` on submit |
| Divider | (page-local) | "or sign in with" rule |
| Continue with Google | `Button` | `variant=google`, `fullWidth` |
| Create an account | link | `primary` text link → `/signup` |

No new reusable components are required beyond the foundation set; the "or sign in with" divider is a small page-local element (promote to `components/ui` only if reused).

---

## 3. Routing

- Route: **`/login`** (App Router segment `app/(auth)/login/page.tsx`; an `(auth)` route group can share a centered layout across 101–103).
- **Forgot Password?** → `/forgot-password` (page 103).
- **Create an account** → `/signup` (page 102).
- **On successful auth** → `/` (Overview, page 104), or a `callbackUrl` query param if present.
- Authenticated users hitting `/login` are redirected to `/` (Overview).

---

## 4. Auth behavior (Better Auth)

### 4.1 Configuration
- Better Auth server instance in `lib/auth.ts`; client helpers in `lib/auth-client.ts`.
- **Email/password** provider enabled.
- **Google OAuth** social provider (`AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET` from env; never committed).
- **Database sessions** (default). Session cookie is httpOnly, secure, SameSite=Lax.
- Mount the Better Auth handler at `app/api/auth/[...all]/route.ts`.
- Database: a Better Auth-compatible store (Postgres recommended). Schema/migrations generated via Better Auth CLI. The concrete DB provisioning is an implementation-plan detail, not fixed here.

### 4.2 Email/password submit
1. Client validates (see §5), sets the Login button to `loading`.
2. Calls Better Auth sign-in (email, password, `rememberMe` from the checkbox).
3. On success → redirect to `callbackUrl` or `/`.
4. On failure → show an inline form-level error (generic "Invalid email or password" — do not reveal which field was wrong), clear `loading`.

### 4.3 "Keep me signed in"
- Checked → long-lived/persistent session (extended `expiresIn`).
- Unchecked → shorter session that expires sooner (e.g. browser-session / short TTL).
- Implemented via Better Auth's `rememberMe` session option — **not** a different token type. Revocation still applies in both cases.

### 4.4 Continue with Google
- Triggers Better Auth Google OAuth flow; on return, same redirect rules as §4.2.

### 4.5 Session model rationale
Database sessions (opaque cookie + session row) are used over stateless JWT so logout, password change, and "sign out all devices" revoke access **immediately** — essential for a financial product. A JWT/cookie-cache layer can be added later for edge verification without abandoning revocation.

---

## 5. Validation & error states

- **Email:** required; valid email format. Invalid → input `error` state + helper text.
- **Password:** required (non-empty for login; no strength rules on the login screen).
- **Form-level auth error:** generic message above or below the Login button using `expense` color.
- **Loading:** Login (and Google) buttons disable + show loading during the request; prevent double-submit.
- **Network/unexpected error:** generic "Something went wrong, please try again."
- Validation runs on submit; field errors may also clear on change.

---

## 6. State

Local component state only on this screen:
- `email`, `password` field values.
- `showPassword` (password input internal).
- `rememberMe` (checkbox).
- `isSubmitting`, `formError`.

No global state. Session is established by Better Auth (cookie); server components read it via the Better Auth server API.

---

## 7. Accessibility & responsive

- Inputs have associated `<label>`s; show/hide toggle is a labeled button (`aria-label`, `aria-pressed`).
- "Forgot Password?" / "Create an account" are real links, keyboard-focusable.
- Visible focus rings (token-based).
- Form submits on Enter; error text linked via `aria-describedby`.
- Layout: centered column, comfortable padding; on small screens the column goes full-width with horizontal padding. Inputs/buttons are full-width within the column.

---

## 8. Acceptance criteria

1. `/login` renders the screen matching `layers/login.png` (logo, email, password+toggle, forgot link, remember checkbox, Login, divider, Google, create-account link) using foundation components/tokens.
2. Valid email/password submit signs the user in via Better Auth and redirects to `/` (or `callbackUrl`).
3. Invalid credentials show a generic inline error without revealing which field failed.
4. "Keep me signed in" controls session persistence (longer vs shorter expiry) via Better Auth `rememberMe`.
5. "Continue with Google" completes Google OAuth and establishes a session.
6. "Forgot Password?" → `/forgot-password`; "Create an account" → `/signup`.
7. An already-authenticated user visiting `/login` is redirected to `/`.
8. Password show/hide toggle works and is accessible.
9. Submit is disabled / shows loading during the request; no double-submit.

---

## 9. Testing

- **Component (Vitest + RTL):** renders all regions; show/hide toggle; client-side email validation; submit disabled while loading; error message rendered on failed sign-in (mocked auth client).
- **Auth integration (deferred to a backend-focused plan):** real Better Auth credential + Google flows, session persistence, redirect-when-authenticated. Noted here; the login *screen* spec focuses on UI + client wiring.

---

## 10. Open questions / notes

- **Database choice** (Postgres vs other) and hosting are deferred to the implementation plan — Better Auth supports several; this spec assumes a SQL store.
- **Google OAuth credentials** must be provisioned (Google Cloud console) before the social button works end-to-end.
- The shared `(auth)` layout for 101–103 will be finalized when pages 102/103 are spec'd.
