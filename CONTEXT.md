# CONTEXT.md — Maison Élevé

> Private atelier for the world's most considered residences. A cinematic, editorial
> luxury real-estate experience built to feel handcrafted by an award-winning agency.

This document is the single source of truth for the project's intent, architecture,
and conventions. Read it before changing anything.

---

## 1. Brand & voice

- **Name:** Maison Élevé — "Residences beyond ownership. Composed, never listed."
- **Tone:** discreet, editorial, premium. Copy is written in the voice of a private
  atelier, not a marketplace. Avoid "buy/sell", "listing", "cheap", "deal".
- **Visual language:** monochrome + gold, art-directed (not a dark/light inversion),
  large fluid serif display type (Fraunces), mono labels (Geist Mono), generous
  whitespace, asymmetrical grids, film grain, duotone imagery, soft shadows.

## 2. Tech stack

| Concern            | Choice                                            |
| ------------------ | ------------------------------------------------- |
| Framework          | Next.js 16 (App Router)                           |
| Language           | TypeScript (strict)                               |
| Styling            | Tailwind CSS v4 (`@import "tailwindcss"`)         |
| Animation          | Framer Motion (`m`, `AnimatePresence`, `LazyMotion`) |
| Forms             | React Hook Form + Zod (`@hookform/resolvers`)     |
| Backend / DB       | Supabase (Postgres + Auth + Storage)              |
| Auth client        | `@supabase/ssr`                                   |
| Toasts             | Sonner (restyled to brand in `ToastProvider`)     |
| Icons              | `lucide-react` (+ inline SVG for WhatsApp/Telegram) |

> **Note on Next.js:** this is Next.js 16, not 15. It has breaking changes from
> training data — consult `node_modules/next/dist/docs/` before non-trivial framework
> usage. Heed deprecation notices.

## 3. Project structure

```
src/
  app/
    layout.tsx            # Root layout: fonts, theme script, providers, Nav/Footer
    page.tsx              # Homepage (12 sections)
    loading.tsx           # Route-level full-screen loader
    globals.css           # Design system: theme tokens, type scale, utilities
    account/              # User dashboard (login, signup, profile, saved, ...)
    admin/                # Admin panel (residences, submissions, ...)
    api/contact/route.ts  # Contact form endpoint
    contact/              # Contact page
  components/
    sections/             # Homepage sections (Hero, Features, Process, ...)
    ui/                   # Reusable primitives (Reveal, Modal, Loading, ...)
    auth/                 # AuthProvider, AuthForm, UserMenu, LoginDialog
    contact/              # ContactForm
    Nav.tsx, Footer.tsx
  hooks/                  # useLoading, useOnlineStatus
  lib/
    cn.ts                 # className merge (clsx + tailwind-merge)
    messages.ts           # Centralized copy/strings
    validation.ts         # Hand-rolled validators (non-form use)
    validation/zod.ts     # Zod schemas for RHF forms
    types.ts              # Shared DB/domain types
    supabase/             # server.ts, browser.ts, admin.ts, storage.ts, queries.ts
    auth/                 # require-user.ts, require-admin.ts
supabase/                 # SQL: schema.sql, rls.sql, storage.sql, seed.sql
public/images/            # Local optimized webp imagery
scripts/                  # Image optimization scripts
```

## 4. Design system (globals.css)

Theme tokens live in `:root,[data-theme="dark"]` and `[data-theme="light"]`.
Reference them via CSS variables, never hard-coded hex in components:

- `--bg`, `--bg-soft`, `--bg-elev`, `--fg`, `--fg-soft`, `--fg-mute`
- `--line`, `--line-strong`, `--accent`, `--accent-soft`
- `--shadow`, `--hero-grad`, `--grain-opacity`, `--duo`

Key utility classes: `.display` (Fraunces 300), `.serif`, `.mono-label`,
`.gold-text`, `.rule`, `.grain`, `.duotone`, `.form-input`, `.glow-edge`.

**Theme switching:** `ThemeToggle` flips `data-theme` on `<html>`; an inline
script in `layout.tsx` sets it before paint to avoid flash. Always respect
`prefers-reduced-motion`.

## 5. Supabase integration

Three clients, each with a clear boundary:
- `lib/supabase/server.ts` — Server Components / Server Actions (`createServerClient`, cookies).
- `lib/supabase/browser.ts` — Client components (`createBrowserClient`); returns `null` if unconfigured.
- `lib/supabase/admin.ts` — Service role, **server only**, bypasses RLS.

When env vars are absent, clients return `null` and pages fall back to demo data
(`queries.ts`) so the UI never crashes. Set `.env.local` (copy from
`.env.local.example`) to enable live data.

**SQL to run (in this order) in the Supabase SQL editor:**
1. `supabase/schema.sql`
2. `supabase/rls.sql`
3. `supabase/storage.sql`
4. `supabase/seed.sql` (optional demo content)

Admin access requires BOTH `app_metadata.role = 'admin'` on the user AND the email
listed in `ADMIN_EMAILS` (server env). See `lib/auth/require-admin.ts`.

## 6. Conventions

- **Server vs client:** keep components Server Components by default; add `"use client"`
  only when interactivity/animation/hooks require it.
- **Animation:** use the brand `Reveal` wrapper for scroll reveals; `m` + `LazyMotion`
  (strict) elsewhere. No layout-thrash; prefer transform/opacity.
- **Forms:** build with React Hook Form + Zod; error copy comes from `lib/messages.ts`.
- **Feedback:** toasts via `useToast()`; confirm destructive actions with `ConfirmDialog`.
- **Imagery:** real local stock photos in `public/images/*.webp`, optimized via
  `scripts/optimize-images.mjs`. Never commit AI-generated images or external URLs.
- **Type safety:** strict TS; no `any` in app code.
- **Accessibility:** semantic landmarks, labelled controls, visible focus, reduced-motion.

## 7. Routes map

User: `/account/login`, `/account/signup`, `/account/forgot-password`,
`/account/reset-password`, `/account/verify`, `/account` (dashboard), `/account/profile`,
`/account/saved`, `/account/properties`, `/account/appointments`, `/account/favorites`,
`/account/settings`.

Admin: `/admin`, `/admin/properties`, `/admin/categories`, `/admin/agents`,
`/admin/customers`, `/admin/bookings`, `/admin/messages`, `/admin/users`,
`/admin/settings`, `/admin/submissions`.

Public: `/` (home), `/contact`.

## 8. Common commands

```bash
npm run dev      # dev server
npm run build    # production build
npx tsc --noEmit # type check
```
