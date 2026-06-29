# Page 111 + 112 — Settings (Account + Security) — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Screen:** `111. Settings` (Account tab) + `112. Settings` (Security tab) · PNGs: `layers/settings.png`, `layers/settings-security.png`
**Route:** `/settings` (one screen, two tabs)
**Type:** Screen (frontend / composition) spec.
**Depends on:**
- [Dashboard App Shell spec](./2026-06-29-dashboard-app-shell-design.md) — renders inside it (Settings = active nav); the shell consumes this screen's **profile** domain (`getCurrentUser`).
- [Design-System Foundation spec](./2026-06-29-design-system-foundation-design.md) — `Input` family, `Button`, `Tabs`.
- [Dashboard Widget Catalog spec](./2026-06-29-dashboard-widget-catalog-design.md) — `AvatarUpload` (§2.17), `Tabs` (§2.18).
- [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) — DAL reads; updates via Server Actions.
- [Login spec](./2026-06-29-page-101-login-design.md) — Better Auth (password change here).

> `111` and `112` are **two tabs of one screen**, not separate routes. The Security view is `112`; both share the `/settings` shell + tab bar.

---

## 1. Purpose

Lets the user manage their profile (name, email, username, phone, avatar) and change their password — split across **Account** and **Security** tabs.

---

## 2. Layout

A `WidgetCard` containing a **`Tabs`** bar (**Account** | **Security**), then the active tab's form. Tab selection via URL (`/settings?tab=security`) so it's server-rendered and linkable. The "View profile" affordance in the shell's profile chip links here.

### 2.1 Account tab — `111` (from `layers/settings.png`)

Left column (form):
- **Full name** — text input (Tanzir Rahman).
- **Email** — email input (tanzir.rahman@email.com).
- **Username** — text input (tanzir.rahman).
- **Phone Number** — phone input (country code `+880` + number).
- **Update Profile** — `primary` button (submits).

Right column:
- **Your Profile Picture** — `AvatarUpload` dashed dropzone ("Upload your photo").

### 2.2 Security tab — `112` (from `layers/settings-security.png`)

- **Old Password** — password input (show/hide).
- **New Password** — password input (show/hide); password policy helper.
- **Retype Password** — password input (show/hide); must match New.
- **Phone Number** — phone input (display/confirm, same as Account).
- **Update Password** — `primary` button (submits).

### Component mapping (foundation + catalog)

| Region | Component |
|--------|-----------|
| Tab bar | `Tabs` (§2.18) |
| Text/email/username/phone fields | `Input` family (foundation) |
| Password fields | `Input` `type=password` (show/hide) |
| Avatar | `AvatarUpload` (§2.17) |
| Submit | `Button` (`primary`) |

---

## 3. Routing & data flow

Server Component (`app/(dashboard)/settings/page.tsx`) reads the current user's profile via the **profile** DAL (auth-scoped) and renders the active tab (from `?tab=`). Forms are `"use client"` leaves; submits are Server Actions. After a successful Account update, `revalidatePath('/settings')` and the shell (greeting/profile chip) via `revalidatePath('/', 'layout')`.

---

## 4. Behavior

### 4.1 Account — Update Profile
- Server Action `profile.updateProfile({ fullName, email, username, phone })` (+ avatar — see 4.3). Auth-scoped to the current user.
- **Email change** may require re-verification (Better Auth) — if enabled, changing email triggers a verify step. Flagged in §8 (default: update directly unless verification is enabled).
- Validation: name/username required; valid email; valid phone; username uniqueness checked server-side (clear error if taken).

### 4.2 Security — Update Password
- Server Action backed by Better Auth **`changePassword({ currentPassword, newPassword, revokeOtherSessions? })`**.
- Requires **Old Password** (verified by Better Auth); **New** must meet the password policy (shared with Signup/Reset); **Retype** must match New (client-checked).
- **Recommended:** `revokeOtherSessions: true` so changing the password signs out other devices (DB sessions → immediate) — appropriate for a financial app.
- On success: show confirmation; keep the current session signed in.

### 4.3 Avatar upload
- `AvatarUpload` selects an image; the action uploads it and stores the resulting `avatarUrl` on the profile.
- ⚠️ **File storage strategy** (local/dev vs object storage like S3/R2) is not in the kit and is an implementation-plan decision; the spec assumes an `avatarUrl` is persisted and surfaced via the profile.

---

## 5. Domain data contract (profile/user domain — primary seeding)

This screen defines the **profile** domain that the app shell already consumes (`getCurrentUser`).

- `profile.getProfile()` → `{ fullName, email, username, phone, avatarUrl? }` (auth-scoped). The shell's `getCurrentUser()` is this (or a subset: name + avatar).
- `profile.updateProfile(input)` (Server Action) — auth-scoped; validates email/username (uniqueness).
- Password change is **not** a profile function — it goes through Better Auth `changePassword` (auth, not the profile DAL).

The profile maps onto Better Auth's `user` table (name, email, image) plus app-specific fields (username, phone) — defined in the profile/auth BE spec. No separate "profile" table needed if these live on `user`; otherwise a 1:1 `profile` table.

---

## 6. Accessibility & responsive

- `Tabs` are an accessible tablist (`role="tab"`/`aria-selected`); active tab reflected in URL.
- All inputs have `<label>`s; password fields have labeled show/hide toggles; `AvatarUpload` is a labeled file input with keyboard access.
- Forms submit on Enter; errors via `aria-describedby`; success announced (`aria-live`).
- Two-column Account layout collapses to single column on small screens; no horizontal overflow.

---

## 7. Acceptance criteria

1. `/settings` (Settings nav active) renders the `Tabs` bar + Account form matching `layers/settings.png`; `?tab=security` renders the Security form matching `layers/settings-security.png`.
2. Account fields prefill from `profile.getProfile()` (server-side, auth-scoped); **Update Profile** persists via `profile.updateProfile`, validates email/username (uniqueness), and refreshes the shell (greeting/profile chip).
3. **Update Password** uses Better Auth `changePassword` (verifies Old, enforces policy on New, Retype must match), recommended `revokeOtherSessions: true`.
4. `AvatarUpload` selects + persists an avatar (`avatarUrl`) shown in the shell.
5. Tabs are URL-driven and accessible; password show/hide works; layout responsive.
6. No raw hex; shared types/helpers respected.

---

## 8. Open questions / notes

- **Email re-verification** on change: off by default (direct update) unless Better Auth `requireEmailVerification` is enabled; if enabled, add a verify step. Consistent with the Signup spec's deferred verification decision.
- **File storage** for avatars (local vs S3/R2) — implementation-plan decision; spec assumes a persisted `avatarUrl`.
- **Username uniqueness** + allowed charset enumerated in the profile BE spec.
- **Phone on Security tab:** appears on both tabs (display/confirm); it is the same profile field — editing belongs to the Account tab. Treat the Security-tab phone as read-only/confirmation unless product says otherwise.
- **Session behavior is intentionally different from reset (103b):** the in-app password *change* keeps the current session signed in (the user is authenticated and just changed their password) and optionally revokes *other* sessions; the forgot-password *reset* (103b, unauthenticated) does **not** auto-login. Both are correct — not a contradiction.
- This screen completes the **profile** domain consumed by the app shell, and ties the in-app password change to Better Auth (complementing the forgot-password reset flow, 103/103b).
