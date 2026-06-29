# Backend Architecture — Next.js Full-Stack — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Decision:** Next.js 16 (App Router) **full-stack monolith** — no separate backend service. Server Components for reads, Server Actions for mutations, Route Handlers for auth/webhooks/external integrations. Drizzle→Postgres underneath, Better Auth for sessions.
**Relates to:**
- [Data Layer spec](./2026-06-29-data-layer-orm-design.md) — Postgres + Drizzle this layer sits on.
- [Login spec](./2026-06-29-page-101-login-design.md) — Better Auth runs inside this app.
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — same app.

---

## 1. Purpose & decision

Finebank is a single web dashboard, so the backend is the Next.js app itself: one codebase, one deploy, end-to-end shared TypeScript types (DB row → server → UI), no API contract to maintain between separate services. This document defines the **server-side architecture and its security model** — the contract every page spec builds on.

A separate backend service (NestJS/Hono/Go/etc.) is explicitly **out of scope** and only revisited if multiple clients (e.g. a mobile app) need a shared API, heavy non-HTTP workloads appear, or org boundaries demand it. Route Handlers can expose a clean API later without rework now.

---

## 2. Architecture principles

- **Server-first.** Components are Server Components by default. `"use client"` is added only at **leaf nodes** that need interactivity (inputs, toggles, charts). UI tree stays server-rendered; minimal JS to the browser.
- **Direct data access, no internal API hop.** Server Components and Server Actions talk to the database through the Data Access Layer directly — no self-fetching over HTTP.
- **Layered:** Presentation (RSC + client leaves) → **Data Access Layer (DAL)** → Drizzle client → Postgres. Domain/business logic lives in the DAL or a thin service module beneath it, never in components.

---

## 3. The three server primitives — when to use each

| Primitive | Use for | Notes |
|---|---|---|
| **Server Components** | Initial **reads** / page data | Call DAL functions directly; render on server; zero client JS for data |
| **Server Actions** (`"use server"`) | **Mutations** from forms/UI (create transaction, update goal, settings, logout) | POST-only; integrate with caching/revalidation; **must** verify auth+authz inside |
| **Route Handlers** (`app/api/.../route.ts`) | **External** surface: Better Auth `[...all]`, OAuth callbacks, webhooks, any future public/mobile API | Manual CSRF care required; explicit auth checks |

Default to **Server Actions** for app mutations; reach for Route Handlers only when something outside the app calls in.

---

## 4. Data Access Layer (DAL) — the core pattern

All database access is consolidated into a **Data Access Layer**, not scattered across components and actions. This is the 2026-recommended foundation: consistent access, far fewer authorization bugs, one place to audit.

Rules:
1. Every DAL module starts with **`import 'server-only'`** so it can never be bundled to the client.
2. The DAL is the **only** place that imports the Drizzle client. Components/actions call DAL functions; they never touch `db` directly.
3. **Auth + authz live inside DAL functions.** Each sensitive function resolves the current session and verifies the user may act on the *specific* resource (ownership / role) — not just "is logged in."
4. Functions are feature-scoped (e.g. `db/dal/transactions.ts`) and return typed domain data.

Example shape (illustrative):
```ts
import 'server-only'
import { getCurrentSession } from '@/lib/auth-helpers'

export async function getTransactionsForCurrentUser() {
  const session = await getCurrentSession()
  if (!session) throw new UnauthorizedError()
  return db.select()...where(eq(transactions.userId, session.user.id))
}
```

---

## 5. Security model — defense in depth

**Middleware is NOT a security boundary.** It runs at the edge for routing and optimistic redirects (e.g. bounce unauthenticated users away from `/` to `/login`) — it is a UX/perf optimization, never the last line of defense.

Real authorization happens deeper, at every entry point:

- **Server Actions:** treat as reachable via direct POST. Verify authentication **and** authorization inside each one before any mutation. (CSRF is largely mitigated by POST-only + SameSite cookies, but auth checks are still mandatory.)
- **Route Handlers:** verify auth explicitly; implement CSRF protection manually where they accept state-changing requests.
- **DAL:** the final gate — every sensitive read/write re-checks the session and resource ownership.

**Authentication vs authorization:** always check both. Verifying resource ownership in the DAL prevents **IDOR** (a logged-in user reading/altering another user's data by guessing ids).

Sessions come from Better Auth (database-backed → immediate revocation, per the Login spec). A small `lib/auth-helpers.ts` exposes `getCurrentSession()` / `requireSession()` used by the DAL and actions.

---

## 6. Folder structure

```
app/
  (auth)/                 # login, signup, forgot-password (centered layout)
  (dashboard)/            # authed app shell (sidebar) + pages
  api/
    auth/[...all]/route.ts  # Better Auth handler
    .../route.ts            # other external endpoints/webhooks
  actions/                # OR colocated: server actions ("use server")
db/
  index.ts                # Drizzle client (server-only)
  schema/                 # tables
  dal/                    # Data Access Layer — server-only, auth+authz inside
lib/
  auth.ts                 # Better Auth server
  auth-helpers.ts         # getCurrentSession / requireSession
  env.ts                  # validated env
middleware.ts             # edge routing/redirects only (NOT security)
```

Server Actions may be colocated with their feature or grouped under `app/actions/`; either way they delegate to the DAL.

---

## 7. Caching & revalidation

- Server Components leverage Next.js caching; reads are cached and revalidated deliberately (Next 16 Cache Components / explicit caching).
- Server Actions call `revalidatePath` / `revalidateTag` after mutations so the UI reflects new data in a single server roundtrip.
- No client-side data store/fetching layer unless a screen proves it needs one (deferred to that page's spec).

---

## 8. Error handling

- DAL throws typed errors (`UnauthorizedError`, `NotFoundError`, validation errors).
- Server Actions return a structured result (`{ ok, error? }`) for forms to render inline errors; unexpected errors surface a generic message (no internal leakage).
- Route Handlers return appropriate HTTP status codes.
- Auth failures: redirect to `/login` (UX) but the DAL still hard-fails the operation (security).

---

## 9. Testing

- **DAL unit/integration tests** against a disposable Postgres (per Data Layer spec): verify both happy path and that authz blocks cross-user access (IDOR cases).
- **Server Action tests:** assert auth/authz enforced, validation, revalidation triggered.
- **Route Handler tests:** auth + status codes.
- Security-critical assertion: a request without a valid session, and a valid session acting on another user's resource, both fail at the DAL.

---

## 10. Acceptance criteria

1. App is a single Next.js deploy; no separate backend service.
2. Reads happen in Server Components via the DAL; mutations via Server Actions; external/auth/webhooks via Route Handlers.
3. A DAL exists; it is the only importer of the Drizzle client; every DAL module is `server-only`.
4. Every Server Action and sensitive Route Handler verifies authentication **and** authorization; the DAL re-checks session + resource ownership.
5. `middleware.ts` does routing/redirects only and is documented as non-security.
6. Mutations trigger appropriate `revalidatePath`/`revalidateTag`.
7. Tests prove unauthenticated and cross-user (IDOR) access fail at the DAL.

---

## 11. Deferred / notes

- Per-page specs define their own DAL functions, Server Actions, and (if needed) Route Handlers, all following this contract.
- Rate limiting / audit logging for sensitive financial operations: recommended, specified when those features land.
- A future public/mobile API would be added as versioned Route Handlers, reusing the same DAL.
