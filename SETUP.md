# Setup & Deployment Runbook — Maison Élevé

This guide takes the project from a local build to a live, data-backed deployment.

## Prerequisites
- Node 18+ (project uses Next.js 16 / React 19)
- A [Supabase](https://supabase.com) project (free tier is fine)
- A [Vercel](https://vercel.com) account (for hosting) — optional but recommended

---

## 1. Environment variables
Copy the example file and fill in real values:

```bash
cp .env.local.example .env.local
```

| Variable | Where to get it | Notes |
|----------|-----------------|-------|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Project Settings → API → Project URL | Public, safe to expose |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase → Project Settings → API → `anon` `public` key | Public, RLS-protected |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase → Project Settings → API → `service_role` key | **Server-only.** Never prefix with `NEXT_PUBLIC_` and never commit it |
| `ADMIN_EMAILS` | Your email(s) | Comma-separated allowlist, e.g. `devahsanulhuda@gmail.com` |

> Without these, the app still builds and runs using **demo/mock data** (no database).

---

## 2. Provision the database (run in this order)
Open the Supabase SQL Editor and run each file **in order**:

1. `supabase/schema.sql` — tables, enums, triggers (`handle_new_user` auto-creates a profile from `raw_user_meta_data`)
2. `supabase/rls.sql` — Row Level Security policies + `is_admin()` helper
3. `supabase/storage.sql` — `media` bucket + object policies (folders: `avatars`, `properties`, `news`)
4. `supabase/seed.sql` — demo categories, properties, agents, testimonials, news

> The `handle_new_user` trigger reads `first_name`, `last_name`, `phone` from sign-up metadata, so the Sign Up form fields flow straight into the profile.

---

## 3. Create your admin user
1. In the app, go to `/account/signup` and register with the email you put in `ADMIN_EMAILS`.
2. Confirm the email (Supabase Auth → Users, or via the confirmation email).
3. In Supabase, open that user → **Edit** → set `app_metadata` to:
   ```json
   { "role": "admin" }
   ```
4. The admin dashboard (`/admin`) is gated by **both** `ADMIN_EMAILS` *and* `app_metadata.role === "admin"`.

---

## 4. Local development
```bash
npm install
npm run dev      # http://localhost:3000
```

Type-check / build:
```bash
npx tsc --noEmit
npm run build
```

---

## 5. Deploy to Vercel
The repo includes `vercel.json` (framework preset + Node version). Two options:

### Option A — Vercel Dashboard (easiest)
1. Push the repo to GitHub.
2. In Vercel, **Import** the repo.
3. Add the same 4 environment variables from step 1 (use "Production" + "Preview" environments).
4. Deploy.

### Option B — Vercel CLI
```bash
vercel login
vercel            # preview deploy
vercel --prod     # production deploy
```
When prompted for environment variables, paste the 4 values from step 1.

---

## 6. Post-deploy checklist
- [ ] `https://<your-domain>/robots.txt` and `/sitemap.xml` resolve
- [ ] `/properties` and `/properties/[id]` render seeded data
- [ ] Sign up → confirm email → profile created automatically
- [ ] Admin email can reach `/admin`
- [ ] Avatar / image upload works (Storage bucket policies applied)
- [ ] Replace demo seed data with real listings, agents, and news

---

## Notes
- The site degrades gracefully: if Supabase env vars are absent, it serves curated demo content so the UI is never empty.
- `public/images/*.webp` are placeholder stock photos — swap for real media via the admin or by replacing the files.
