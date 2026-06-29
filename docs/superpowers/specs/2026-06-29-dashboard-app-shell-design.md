# Dashboard App Shell — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Scope:** The authenticated layout shared by **every** dashboard screen (104–112). Written once; each screen spec references it and only specifies its content area.
**Source:** Visible in `layers/overview.png` (and every dashboard PNG).
**Depends on:**
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — Sidebar, ProfileChip, Logout, Search, Icon, Logo components + tokens.
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — `(dashboard)` route group, auth gate, DAL.
- [Login spec](./2026-06-29-page-101-login-design.md) — Better Auth session / signOut.

---

## 1. Purpose

Defines the persistent chrome around all authenticated screens: the left **sidebar** (brand, primary nav, logout, profile) and the top **header** (greeting, date, notifications, search). Screens render only their main content region inside this shell.

---

## 2. Structure & routing

- **Route group:** `app/(dashboard)/layout.tsx` wraps all dashboard pages.
- **Auth gate:** the layout (and the DAL, per Backend Architecture) require a valid session; unauthenticated requests redirect to `/login?callbackUrl=…`. `middleware.ts` may do an optimistic edge redirect, but enforcement is server-side (layout + DAL) — middleware is not the boundary.
- **Nav → routes:**

| Nav item | Route | Icon |
|----------|-------|------|
| Overview | `/` | grid |
| Balances | `/balances` | wallet |
| Transactions | `/transactions` | transfer |
| Bills | `/bills` | receipt |
| Expenses | `/expenses` | expense |
| Goals | `/goals` | target |
| Settings | `/settings` | gear |

> This is the **top-level nav**, not the complete route map. Some screens are reached by drill-down, not a sidebar item — notably **Account Details (106)** via a balance/account row (e.g. `/balances/[id]`). Such routes are defined in their screen specs; don't treat this table as exhaustive.

---

## 3. Layout (from `layers/overview.png`)

Two regions: a fixed-width **dark sidebar** (left) and a **content column** (right) whose top is the header.

### 3.1 Sidebar (dark)
Dark background (near-black `#191919`), full height, fixed width.
- **Logo** — "FINEbank.IO" wordmark (white/teal variant) at top.
- **Nav list** — the 7 items above. Each `NavItem` has `default` / `hover` / **`active`** states (active = teal fill/accent + white text, per the foundation Sidebar component and frame `66-1754`). Active item derives from the current route.
- **Logout** — `Logout` control near the bottom (icon + label).
- **Profile chip** — `ProfileChip` at the very bottom: avatar + name + "View profile" (links to `/settings` or profile), with an overflow `⋮` affordance.

### 3.2 Header (content column top)
- **Greeting** — "Hello {firstName}" (`h1`/display) + `» {date}` (today's date, `text-muted`).
- **Notifications** — bell icon button with an unread dot indicator.
- **Search** — `Search` field ("Search here") right-aligned.

Below the header, the screen's main content renders (a scrollable region on `background`/`surface-subtle`).

### Component mapping (foundation spec)

| Region | Component |
|--------|-----------|
| Logo | `Logo` (light/dark variant) |
| Nav items | `Sidebar` + `NavItem` (active/default/hover) |
| Logout | `Logout` |
| Profile chip | `ProfileChip` |
| Greeting/date | text (display + muted) |
| Notifications | `Icon` (bell) + unread dot — small page-local control |
| Search | `Search` |

---

## 4. Data needs (DAL)

The shell consumes the **user/profile** domain (spec'd just-in-time when first needed):
- **Current user** — `firstName`/`name`, avatar — for greeting + profile chip. From the session/profile DAL (`getCurrentUser()`).
- **Date** — current date for the greeting line (display only). **Server-rendered** (formatted in the layout Server Component) to avoid SSR/client hydration mismatch.
- **Notifications** — unread indicator. **Deferred (decided):** render the **static unread dot** to match the PNG, with **no panel/behavior** wired yet. Do not hide it. Real notifications are a future feature/spec.
- **Active nav** — derived from the current pathname (no data).

The shell reads user data in the `(dashboard)/layout.tsx` Server Component via the DAL; it never fetches client-side.

---

## 5. Interactions & state

- **Active nav highlight** — based on current route.
- **Logout** — Server Action calling Better Auth `signOut`, then redirect to `/login`. DB session is destroyed (immediate revocation).
- **Search** — submits a query; **behavior deferred** (global search is its own feature/spec). For now the input is present and styled; wire to a no-op or a basic route when search is specified.
- **Notifications** — static unread dot only; no panel/click behavior yet (**deferred** with the notifications feature).

---

## 6. Responsive

The Figma kit is desktop-first. Required behavior:
- **Desktop (≥1024px):** sidebar fixed and visible; content column fills the rest.
- **Below 1024px:** sidebar collapses to an off-canvas drawer toggled by a menu button in the header; content goes full-width. Header items wrap/condense (search may collapse to an icon).
Exact breakpoints finalized during implementation; the shell must not assume a fixed viewport.

---

## 7. Accessibility

- Sidebar is a `<nav>` with a labeled list; active item carries `aria-current="page"`.
- Logout and notifications are real buttons with accessible labels; search has a label.
- Keyboard navigable; visible focus rings (tokens).
- Drawer (mobile) is focus-trapped when open and closable via Escape.

---

## 8. Acceptance criteria

1. `(dashboard)/layout.tsx` renders the dark sidebar (logo, 7 nav items, logout, profile chip) + header (greeting+date, notifications, search) using foundation components/tokens, matching `layers/overview.png`.
2. Unauthenticated access to any dashboard route redirects to `/login`; enforcement is server-side.
3. The active nav item reflects the current route (`aria-current`).
4. Greeting + profile chip show the current user's real name/avatar via the DAL (server-side).
5. Logout destroys the session (Better Auth) and redirects to `/login`.
6. Layout is responsive: sidebar becomes a drawer below the breakpoint; no horizontal overflow.
7. Notifications render as a **static unread dot** (no panel); search renders and is styled but its query behavior is deferred. Both documented as deferred features.

---

## 9. Testing

- **Component (Vitest + RTL):** sidebar renders all nav items; active state from a given route; logout triggers the signOut action (mocked); responsive drawer toggles.
- **Integration (deferred to backend plan):** unauthenticated redirect; real user data in greeting/profile.

---

## 10. Deferred / notes

- **Notifications** and **global search** are separate features with their own specs; the shell only reserves their UI slots.
- **User/profile DAL** (`getCurrentUser`) is defined with the Settings/profile domain spec (written just-in-time) but consumed here first.
- Sidebar nav order/labels match the Figma layer list exactly.
