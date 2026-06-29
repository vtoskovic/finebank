# Finebank Design-System Foundation — Design Spec

**Date:** 2026-06-29
**Status:** Approved (brainstorming) → ready for implementation plan
**Source of truth:** Figma "Finebank — Financial Management Dashboard UI Kit" (Community), file key `WeMDHsbVvefqfCjfhEmPEN`, frames `418-6433` (component kit), `66-1754` (icons/logos/nav states), `418-6459` (type + color tokens).

> Token and component values below were extracted from the three Figma frames above. Figma MCP access on this account is a free **View seat (≈6 reads/month)**, so this spec is the durable, local source of truth — implementation should work from this document, not from live Figma reads.

---

## 1. Purpose & scope

Build the **design-system foundation** for the Finebank financial dashboard: a single Next.js app that holds the design tokens, a reusable component library, and a gallery route that previews every component in all states.

This is the **first** spec. It deliberately covers only the design system (tokens + core components). Real application screens (dashboard, transactions, wallet, settings, etc.) will be specified later, one spec per page, from exported PNG references.

**In scope:** tokens, primitive components, composite components, the gallery preview route, light tests for interactive components.

**Out of scope:** application pages/routing, real or mock business data, auth logic, API integration, charts/data-viz internals (deferred to per-page specs).

---

## 2. Tech stack

- **Next.js** (App Router) + **TypeScript**
- **Tailwind CSS v4** — CSS-first configuration via `@theme` in `globals.css`; tokens defined as CSS custom properties and surfaced as Tailwind utilities.
- **Vitest + React Testing Library** — for interactive components only.
- No Storybook — the in-app gallery route serves as the component preview/QA surface.

---

## 3. Project structure

```
app/
  globals.css        # @theme tokens + base styles
  layout.tsx         # root layout, font wiring (Inter)
  page.tsx           # component gallery (preview every component/state)
components/
  ui/                # one file per component
    button.tsx
    input.tsx        # text/email/password/phone/otp variants
    checkbox.tsx
    icon.tsx         # inline SVG icon set
    logo.tsx
    sidebar.tsx      # nav item (3 states) + sidebar shell
    card.tsx         # credit-card + generic surface card
    list-row.tsx
    modal.tsx
    search.tsx
    profile-chip.tsx
    logout.tsx
lib/
  cn.ts              # className merge helper
```

**Design principle:** each component is self-contained and presentational. Variants and states are driven by typed props. A component can be understood and tested without reading the others; internals can change without breaking consumers.

---

## 4. Design tokens

Single source of truth, defined once in `app/globals.css` under `@theme`. Components reference **semantic** utilities only (e.g. `bg-primary`, `text-expense`, `shadow-card`) — never raw hex.

### 4.1 Color

| Semantic role        | Value      | Notes                          |
|----------------------|------------|--------------------------------|
| `primary`            | `#299D91`  | brand teal; primary buttons, active nav, links |
| `text` (default)     | `#191919`  | near-black, primary text       |
| `text-secondary`     | `#525256`  | secondary text                 |
| `text-muted`         | `#666666`  | muted / helper text            |
| `gray-500`           | `#878787`  | placeholder text               |
| `gray-400`           | `#9F9F9F`  | disabled text / subtle icons   |
| `border`             | `#D1D1D1`  | input borders, dividers        |
| `surface-muted`      | `#E8E8E8`  | subtle fills                   |
| `surface-subtle`     | `#F3F3F3`  | lightest surface / hover bg    |
| `background`         | `#D2D2D2`  | app/page background            |
| `surface`            | `#FFFFFF`  | cards, inputs, modals          |
| `income`             | `#4DAF6E`  | positive amounts               |
| `expense`            | `#E73D1C`  | negative amounts               |

> If the per-page PNGs reveal additional roles (e.g. warning/info, chart palette), extend this table in a later spec rather than inlining ad-hoc colors.

### 4.2 Typography

- **Family:** Inter (wired via `next/font`).
- **Weights:** 300 (Light), 400 (Regular), 500 (Medium), 600 (SemiBold), 700 (Bold), 800 (ExtraBold).
- **Scale / roles** (size / line-height, from the 12/16 → 24/32 range; refined against PNGs as needed):

| Role      | Size / line-height | Weight |
|-----------|--------------------|--------|
| `display` | 24 / 32            | 700–800 |
| `h1`      | 20 / 28            | 700    |
| `h2`      | 18 / 24            | 600    |
| `body`    | 16 / 24            | 400–500 |
| `small`   | 14 / 20            | 400–500 |
| `caption` | 12 / 16            | 400–500 |

### 4.3 Spacing, radius, shadow

- **Spacing:** standard 4px-based scale (`4, 8, 12, 16, 20, 24, 32, 40, 48`).
- **Radius:** `sm` (8), `md` (12), `lg` (16), `full` (pill — buttons render fully rounded per the kit).
- **Shadow:**
  - `shadow-card`: `0 20px 25px rgba(76,103,100,0.10)` + `0 12px 16px rgba(76,103,100,0.05)` (the `#4C6764` ambient pair).

---

## 5. Component inventory

### Tier 1 — Primitives

**Button** — `components/ui/button.tsx`
- Variants: `primary` (teal fill, white text, pill), `secondary` (bordered/subtle), `google` (social — white, border, Google mark + label).
- States: `default`, `hover`, `disabled`. Optional leading/trailing icon. `loading` optional.
- Props: `variant`, `size?`, `disabled`, `leftIcon?`, `rightIcon?`, `fullWidth?`.

**Input family** — `components/ui/input.tsx`
- Variants: `text`, `email`, `password` (show/hide toggle, local state), `phone` (country-code selector + number), `otp` (multi-cell code entry, local state).
- Visual states: `default`, `focus`, `error`, `success`, `disabled`. Supports `label`, `placeholder`, `helperText`/`errorText`.

**Checkbox** — `components/ui/checkbox.tsx`
- States: `unchecked`, `checked`, `disabled`. Controlled via `checked` + `onChange`; optional `label`.

**Icon** — `components/ui/icon.tsx`
- Inline SVG React components for the kit's icon set (from frame `66-1754`). Sized via `size` prop, colored via `currentColor` so semantic text utilities apply.

**Logo** — `components/ui/logo.tsx`
- Finebank brand mark/wordmark as inline SVG; `variant` for mark-only vs full.

**Tabs** — `components/ui/tabs.tsx`
- Underline tab control for switching in-page views. Props: `tabs`, `activeTab`, `onTabChange`. Accessible `role="tablist"` / `role="tab"` / `aria-selected`; active tab carries the `primary` underline.
- The single shared tab primitive — reused by Settings (Account/Security), and the All/Revenue/Expenses tabs in `TransactionList`/`TransactionTable` (widget catalog §2.4/§2.11/§2.18).

### Tier 2 — Composites

**Sidebar** — `components/ui/sidebar.tsx`
- `NavItem` with states `active` (teal accent), `default`, `hover` (from frame `66-1754`).
- `Sidebar` shell composing logo + nav items + footer (profile/logout).

**Card** — `components/ui/card.tsx`
- `CreditCard`: balance, card number (masked), holder, network — the kit's card visual.
- `SurfaceCard`: generic white rounded container with `shadow-card`, used to wrap dashboard widgets.

**ListRow** — `components/ui/list-row.tsx`
- Transaction-style row: leading icon/avatar, title + subtitle, trailing amount (colored `income`/`expense`), optional meta/date.

**Modal** — `components/ui/modal.tsx`
- Overlay + centered surface, header (title + close), body slot, footer actions. Closes on overlay click / Escape.

**Search** — `components/ui/search.tsx`
- Input with leading search icon, placeholder, optional clear button.

**ProfileChip** — `components/ui/profile-chip.tsx`
- Avatar + name (+ optional role/email), as seen in the kit's profile link.

**Logout** — `components/ui/logout.tsx`
- Logout control (icon + label) with default/hover; variants per the kit.

---

## 6. Data flow & state

Components are presentational. Local `useState` only where interaction requires it:
- **Password input** — toggle visibility.
- **OTP input** — per-cell value + focus advancement.
- **Checkbox** — controlled (`checked`/`onChange`), but supports uncontrolled default.
- **Modal** — `open`/`onClose` controlled by the consumer.

No global state, no data fetching, no context providers in this spec.

---

## 7. Error handling & visual states

- Inputs expose `error` and `success` states as **visual variants** (border color, helper/error text color via `expense`/`income`). This spec defines the *appearance* of these states, not validation logic.
- Disabled states use `gray-400` text and reduced-emphasis surfaces.
- Buttons/links provide visible `hover` and `disabled` styling matching the kit.

---

## 8. Testing strategy

- **Vitest + React Testing Library** for interactive components:
  - Password input toggles visibility on button click.
  - OTP input accepts digits and advances focus; backspace retreats.
  - Checkbox toggles and fires `onChange`.
  - Modal closes on overlay click and Escape.
- **Gallery route (`app/page.tsx`)** renders every component in every variant/state for visual review — the primary QA surface for non-interactive presentation.
- No e2e in this spec.

---

## 9. Acceptance criteria

1. `app/globals.css` defines all tokens in §4 via Tailwind v4 `@theme`; no raw hex appears in any component.
2. Every component in §5 (both tiers) exists in `components/ui/`, typed, with the listed variants/states.
3. The gallery route renders all components in all variants/states and runs without errors.
4. Inter is wired via `next/font` and applied app-wide.
5. Interactive-component tests in §8 pass.
6. `npm run build` (or equivalent) succeeds with no type errors.

---

## 10. Follow-on work (not this spec)

- Per-page specs for each screen, authored from exported PNG references (user will provide a folder of component/page PNGs). Each page spec composes the components defined here.
- Token refinements (additional color roles, exact type metrics) as the PNGs reveal them.
