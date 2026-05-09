# The Gallery of Light

A creative-marketplace web app: portfolios, gigs, applications, signed collaboration agreements, reviews, and a "Portfolio Shield" image-monitoring tool. Built with **React + TypeScript + Vite** on the frontend and **Supabase** (Postgres + Auth + Storage) on the backend.

## File structure

```
the-gallery-of-light/
├── App.tsx
├── index.html
├── index.tsx
├── package.json
├── tsconfig.json
├── vite.config.ts
├── .env.example
├── components/                # Header, Footer, AuthForm, ProtectedRoute, cards, modals, PDF
├── context/
│   └── AuthContext.tsx        # Wraps Supabase auth (session + onAuthStateChange)
├── hooks/
│   └── useAuth.ts
├── lib/
│   ├── supabaseClient.ts      # Typed Supabase client
│   ├── database.types.ts      # DB row/insert/update types + RPC signatures
│   └── env.d.ts               # Vite env typing
├── pages/                     # Home, Discover, Gigs, GigDetail, CreateGig,
│                              # Profile, CreateProfile (edit), MyAgreements,
│                              # Agreement, PortfolioShield, SignIn, SignUp, NotFound
├── services/
│   ├── authService.ts         # signUp, signIn, signOut, getCurrentUser, onAuthChange
│   ├── profileService.ts      # fetchProfiles, fetchProfileById/ByUserId, upsertProfile
│   ├── gigService.ts          # fetchGigs, fetchGigById, fetchGigsByProfileId, createGig
│   ├── applicationService.ts  # apply / list / hasUserApplied / acceptApplication (RPC)
│   ├── agreementService.ts    # fetch / sign (RPC)
│   ├── reviewService.ts       # submit / fetch
│   ├── shieldService.ts       # monitor portfolio images
│   ├── storageService.ts      # avatar + portfolio uploads to Supabase Storage
│   └── geminiService.ts       # Optional bio generation
├── supabase/
│   └── migrations/
│       └── 0001_init.sql      # Schema, RLS, triggers, RPCs, storage policies
├── types.ts
└── README.md
```

## Stack

- **Frontend:** React 19, TypeScript, Vite, React Router v7, Tailwind (CDN), lucide-react.
- **Backend:** Supabase — Postgres, Auth (email + password), Storage (`avatars`, `portfolio` buckets).
- **Optional:** Google Gemini for AI bio generation.

## What lives where

### Database (Postgres)

Tables (all under `public`, all RLS-enabled):

| Table | Purpose |
|---|---|
| `profiles` | One row per user. Auto-created by trigger on `auth.users` insert. |
| `portfolio_images` | Per-profile portfolio. |
| `gigs` | Open opportunities. |
| `applications` | Users applying to gigs (unique per `(gig, applicant)`). |
| `agreements` | Created by `accept_application` RPC; signed by `sign_agreement` RPC. |
| `reviews` | One per `(gig, reviewer, reviewee)`; only allowed if a Signed agreement exists. |
| `monitored_images` + `infringement_matches` | Portfolio Shield monitoring + matches. |

RPCs (`security definer`, locked down to `authenticated`):

- `accept_application(p_application_id uuid)` — atomic accept + create agreement; only the gig poster may call it.
- `sign_agreement(p_agreement_id uuid)` — only the hired creative can sign.

Storage:

- Bucket `avatars` (public read, owner-only write under `<auth.uid()>/...`).
- Bucket `portfolio` (same convention).

### Frontend ↔ Backend mapping

- **Auth:** `services/authService.ts` → `supabase.auth`. `AuthContext` subscribes to `onAuthStateChange` so session refresh works automatically.
- **Reads:** Public selects on `profiles`, `portfolio_images`, `gigs`, `reviews` are open; everything else is owner / participant gated by RLS.
- **Writes:** Direct table writes for things callers should be allowed to do (apply, edit own profile, post own gig). State machines (`accept`, `sign`) go through RPCs to keep transitions atomic and authorization on the database side.
- **Files:** All uploads route through `storageService.ts` and store under `<userId>/<filename>` so the storage RLS policies grant write access only to the owner.

## Setup

### 1. Create the Supabase project

1. Sign in at https://supabase.com and create a **New project**.
2. Wait for the project to provision.
3. **Settings → API:** copy `Project URL` and `anon` public key.
4. **Authentication → Providers → Email:** enable. For local dev you can disable "Confirm email" so sign-up logs you in immediately. For production, leave email confirmation **on**.

### 2. Run the migration

In the Supabase dashboard, **SQL Editor → New query**, paste the contents of `supabase/migrations/0001_init.sql`, and run.

The migration will:
- create all tables, enums, indexes;
- install the auto-create-profile trigger;
- enable RLS and define every policy;
- create the `accept_application` and `sign_agreement` RPCs;
- create the `avatars` and `portfolio` storage buckets and their policies.

If you prefer the CLI:

```bash
npm install -g supabase
supabase login
supabase link --project-ref <YOUR-PROJECT-REF>
supabase db push
```

### 3. Configure the frontend

```bash
cd the-gallery-of-light
cp .env.example .env.local
```

Fill in `.env.local`:

```
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-public-key>
GEMINI_API_KEY=                     # optional
```

### 4. Install + run

```bash
npm install
npm run dev
```

Visit http://localhost:3000.

### 5. Smoke test

1. **Sign up** — creates an `auth.users` row; the trigger inserts a `profiles` row.
2. **Edit profile** — uploads avatar + portfolio images to Supabase Storage; RLS confirms only the owner can write.
3. **Post an opportunity** — `gigs` insert succeeds because RLS sees the row's `posted_by_profile_id` belongs to the caller.
4. **Apply with another account** — `applications` insert succeeds; the RLS check prevents applying to your own gig.
5. **Accept the application** (as poster) — calls `accept_application`; the agreement is created atomically.
6. **Sign the agreement** (as creative) — calls `sign_agreement`.
7. **Leave a review** — RLS allows the insert because a Signed agreement links the two profiles for that gig.

## Deployment

### Frontend (Vercel / Netlify / any static host)

1. Push the repo to GitHub.
2. Import into Vercel/Netlify and select `the-gallery-of-light/` as the project root.
3. **Build command:** `npm run build` · **Output dir:** `dist`.
4. Set env vars in the dashboard:
   - `VITE_SUPABASE_URL`
   - `VITE_SUPABASE_ANON_KEY`
   - `GEMINI_API_KEY` (optional)
5. Deploy.

### Backend (Supabase)

Already hosted by Supabase once the migration runs. For production:

- **Auth → URL Configuration:** add your deployed frontend URL to `Site URL` and `Redirect URLs`.
- **Email templates:** customize the confirmation / recovery emails.
- **Database → Backups:** enable PITR if you need point-in-time recovery.
- **Storage:** the buckets default to *public read* so portfolio images load directly via `getPublicUrl`. If you want private images, flip the bucket to private and switch the service to `createSignedUrl(path, ttl)`.

## Production checklist

- [ ] Email confirmation enabled in Supabase Auth.
- [ ] `Site URL` + `Redirect URLs` point to the deployed frontend.
- [ ] `VITE_SUPABASE_*` env vars set in the host platform.
- [ ] No service-role key in any frontend code (only the `anon` key — RLS does the rest).
- [ ] `supabase gen types typescript --project-id <ref> > lib/database.types.ts` re-run after any schema change.
- [ ] Storage buckets reviewed (public vs. private).
- [ ] PITR / backups configured.

## Replacing the Portfolio Shield stub

`services/shieldService.ts` currently fakes infringement scans client-side. To make it real:

1. Write a Supabase Edge Function `scan-image` that calls a reverse-image-search provider (TinEye, SerpAPI, etc.) and inserts results.
2. Replace `startMonitoringImage` to call `supabase.functions.invoke('scan-image', { body: { portfolioImageId } })`.
3. Schedule periodic re-scans with `pg_cron` or a Supabase scheduled function.

## Notes on architecture decisions

- **Trigger creates the profile row on signup**, so the rest of the code can assume every `auth.users` row has exactly one `profiles` row. The "edit profile" page just *updates* this row.
- **State transitions live in RPCs** (`accept_application`, `sign_agreement`) to keep authorization and integrity on the database side, not in the client.
- **Joins use named FK aliases** (`profiles!reviews_reviewer_profile_id_fkey(...)`) because tables like `reviews` and `agreements` reference `profiles` more than once.
- **All services return camelCase domain objects** matching `types.ts`, so the existing UI didn't need to change shape — just imports.
