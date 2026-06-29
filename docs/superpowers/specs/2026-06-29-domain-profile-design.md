# Domain — Profile / User — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Type:** Backend / domain spec — user profile fields + profile DAL; password change delegated to Better Auth.
**Depends on:** [Data Layer spec](./2026-06-29-data-layer-orm-design.md) · [Backend Architecture spec](./2026-06-29-backend-architecture-design.md) · [Login spec](./2026-06-29-page-101-login-design.md) (Better Auth) · [Data Layer §5 auth tables](./2026-06-29-data-layer-orm-design.md).
**Consumed by:** App Shell (greeting + profile chip via `getCurrentUser`) · Settings (111, Account tab) · Settings Security (112, password change).

---

## 1. Purpose

Expose the current user's profile (name, email, username, phone, avatar) for the shell and Settings, allow profile updates, and route password change through Better Auth. This is the **profile** domain the app shell already consumes.

---

## 2. Schema

Profile data lives on **Better Auth's `user` table** (managed by Better Auth: `name`, `email`, `image`) extended with app-specific fields via Better Auth `additionalFields` (or a 1:1 `profile` table if cleaner):

| Field | Source | Notes |
|-------|--------|-------|
| `name` (fullName) | `user.name` | Better Auth |
| `email` | `user.email` | Better Auth (change may need re-verification, §5) |
| `image` (avatarUrl) | `user.image` | Better Auth; set by avatar upload |
| `username` | `user.username` (additionalField) | unique |
| `phone` | `user.phone` (additionalField) | with country code |

No separate password storage here — credentials are owned by Better Auth (`account`/credential).

---

## 3. Entities

```ts
type Profile     = { fullName: string; email: string; username: string; phone: string; avatarUrl?: string }
type CurrentUser = { name: string; avatarUrl?: string }   // shell subset (greeting + profile chip)
```
`CurrentUser.name` === `Profile.fullName` === `user.name` (same source column; `CurrentUser` is just the shell's lighter subset).

---

## 4. DAL functions (`db/dal/profile.ts`, `server-only`)

Session-verified; operate on the **current** user only.

| Function | Signature | Notes |
|----------|-----------|-------|
| `getCurrentUser` | `() → CurrentUser` | shell greeting + profile chip |
| `getProfile` | `() → Profile` | Settings Account tab prefill |
| `updateProfile` | `(input: ProfileInput) → Profile` | **Server Action**; validates email format + **username uniqueness** |

```ts
type ProfileInput = { fullName: string; email: string; username: string; phone: string; avatarUrl?: string }
```

`updateProfile` revalidates `/settings` and the shell (`revalidatePath('/', 'layout')`).

### Password change (not a profile DAL function)
Routed through **Better Auth `changePassword({ currentPassword, newPassword, revokeOtherSessions })`** (Settings Security, 112). Verifies the old password; enforces the shared password policy; recommend `revokeOtherSessions: true`. Keeps the current session signed in.

---

## 5. Security & data handling

- `getCurrentUser`/`getProfile`/`updateProfile` act only on the session user; no `userId` from the caller (IDOR-safe).
- **Email change:** if Better Auth `requireEmailVerification` is enabled, changing email triggers re-verification; default (per Signup spec) is off → direct update. 
- **Username uniqueness** enforced at the DB (unique) + checked in the action with a clear error.
- **Avatar upload:** the action stores the uploaded image and sets `avatarUrl`/`user.image`. File storage strategy (local dev vs object storage like S3/R2) is an implementation-plan decision; the DAL persists a URL.

---

## 6. Testing

- **Schema/migration:** the `username`/`phone` additionalFields (or `profile` table) migration; CI drift check passes.
- **DAL:** `getCurrentUser`/`getProfile` return the session user's data; `updateProfile` validates email + username uniqueness (rejects taken usernames), updates, and revalidates.
- **Password change:** wrong old password rejected; new password must meet policy; `revokeOtherSessions` ends other sessions.
- **IDOR:** no function reads/writes another user.

---

## 7. Acceptance criteria

1. Profile fields (`username`, `phone`) exist on the user model (additionalFields or `profile` table) + committed migration; `avatarUrl` = `user.image`.
2. `getCurrentUser` (shell), `getProfile` (Settings) return the documented shapes, current-user only.
3. `updateProfile` is a session-scoped Server Action validating email + username uniqueness, revalidating `/settings` and the shell.
4. Password change goes through Better Auth `changePassword` (verify old, policy on new, `revokeOtherSessions: true`), keeping the current session.
5. Tests in §6 pass.

---

## 8. Open questions / notes

- **Email re-verification** on change: off by default; enable with Better Auth `requireEmailVerification` if desired (consistent with Signup).
- **Avatar file storage:** local vs S3/R2 — implementation-plan decision; DAL persists a URL.
- **Username charset/length** rules finalized here when implemented.
- This completes the domain BE specs. Remaining pre-implementation item: confirm the **charting library** (Recharts spike).
