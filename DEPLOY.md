# Deploying Cobraa SEO Nexus to Vercel

This is a **TanStack Start** (React 19 + Vite) app with a **Lovable Cloud** backend
(Supabase). It builds to a serverless deployment via Nitro's **Vercel** preset.

## What's inside

- **Framework:** TanStack Start v1 (React 19, Vite 8, Tailwind v4)
- **Backend:** Lovable Cloud (Supabase) — auth, database (RLS), storage
- **Deploy target:** Vercel (Nitro `vercel` preset → emits `.vercel/output`)
- **Package manager:** Bun (lockfile: `bun.lock`)

## 1. Push the code to a Git repo

Unzip the downloaded archive, then push it to GitHub/GitLab/Bitbucket:

```bash
git init
git add -A
git commit -m "Cobraa SEO Nexus"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

## 2. Import the project on Vercel

1. Go to <https://vercel.com/new> and import the repo.
2. Vercel auto-detects the settings from `vercel.json`:
   - **Install Command:** `bun install`
   - **Build Command:** `bun run build`
   - **Output Directory:** `.vercel/output`
   - **Framework Preset:** Other
3. Click **Deploy**. (It will fail the first time if env vars aren't set — that's expected.)

## 3. Set environment variables

In the Vercel project: **Settings → Environment Variables**, add these for the
**Production** and **Preview** environments (values are in `.env.example` — all
publishable / anon-level, no secret key required):

| Key | Value |
| --- | --- |
| `SUPABASE_URL` | `https://oawphmytxynzaoohawqz.supabase.co` |
| `SUPABASE_PROJECT_ID` | `oawphmytxynzaoohawqz` |
| `SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_q8FKQCmRZEpBpoCS5BWUPQ_shm2LUIN` |
| `VITE_SUPABASE_URL` | `https://oawphmytxynzaoohawqz.supabase.co` |
| `VITE_SUPABASE_PROJECT_ID` | `oawphmytxynzaoohawqz` |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | `sb_publishable_q8FKQCmRZEpBpoCS5BWUPQ_shm2LUIN` |

> The `VITE_*` variables are inlined into the browser bundle at build time, so
> they must be set **before** the build runs. The non-`VITE_*` ones are read at
> runtime by server functions.

## 4. Redeploy

After setting env vars, trigger a redeploy (Deployments → ⋯ → Redeploy, or push
a new commit). The build should succeed and the site goes live on a
`*.vercel.app` domain.

## 5. Admin access

The admin dashboard lives at `/dashboard` and is gated to users with the `admin`
role. The seeded admin account is:

- **Username:** `Masood.123`
- **Password:** `Masood.12345678910`

(Log in at `/login`; the username is mapped to the auth email
`masood.123@cobraa.app`.)

## Notes & troubleshooting

- **Backend:** The database, auth, RLS policies, and storage bucket already
  exist on Lovable Cloud — you do **not** need to run migrations again. The
  `supabase/migrations/*.sql` files are included for reference.
- **No service-role key is required.** All admin operations go through RLS
  policies that check the `admin` role on the authenticated session.
- **Build target:** `vite.config.ts` pins Nitro to the `vercel` preset
  (`nitro: { preset: "vercel" }`). On Vercel this emits `.vercel/output`, which
  Vercel deploys via its Build Output API. (Inside the Lovable preview sandbox
  the build is force-pinned to Cloudflare — that's expected and does not affect
  your Vercel build.)
- **Local dev:** `bun install && bun run dev` (copy `.env.example` to `.env`
  first).
