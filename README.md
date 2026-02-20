# ClientCo — Cleaning Business Manager

A minimal web app for a solo cleaning business to manage clients and scheduling.

**Stack:** Next.js 14 (App Router) · TypeScript · Tailwind CSS · Supabase (Postgres + Auth)

---

## 1. Prerequisites

- [Node.js](https://nodejs.org/) v18+ installed
- A [Supabase](https://supabase.com) account (free tier is sufficient)
- A [Vercel](https://vercel.com) account (free tier) for deployment

---

## 2. Local Setup

### Install dependencies

```bash
npm install
```

### Configure environment variables

Open `.env.local` and replace the placeholder values with your real Supabase credentials.
Find them in your Supabase project at: **Dashboard → Settings → API**

```env
NEXT_PUBLIC_SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=YOUR_ANON_KEY_HERE
```

### Run database migration

In the **Supabase Dashboard → SQL Editor**, paste and run the contents of:

```
supabase/migrations/001_init.sql
```

This creates the `clients` and `jobs` tables with Row Level Security enabled.

### Start the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) — you should see the ClientCo Hello World page.

---

## 3. Deploy to Vercel

1. Push this repo to GitHub (make sure `.env.local` is in `.gitignore` — it already is).
2. Go to [vercel.com/new](https://vercel.com/new) and import the GitHub repo.
3. In the Vercel project settings, add the environment variables:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
4. Click **Deploy**. Vercel auto-detects Next.js and handles the build.

---

## 4. Database Schema

### `clients`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key |
| `full_name` | text | Required |
| `phone` | text | |
| `email` | text | |
| `address` | text | |
| `access_notes` | text | e.g. key box code |
| `preferences_notes` | text | e.g. pet allergies |
| `default_rate` | numeric | Hourly/flat rate |
| `created_at` | timestamptz | Auto-set |

### `jobs`
| Column | Type | Notes |
|---|---|---|
| `id` | uuid | Primary key |
| `client_id` | uuid | FK → clients |
| `start_datetime` | timestamptz | Required |
| `end_datetime` | timestamptz | Required |
| `status` | text | `scheduled` / `completed` / `cancelled` |
| `price` | numeric | |
| `job_notes` | text | |
| `created_at` | timestamptz | Auto-set |

---

## 5. Project Structure

```
clientco/
├── src/
│   ├── app/
│   │   ├── layout.tsx        # Root layout
│   │   ├── page.tsx          # Hello World / landing page
│   │   └── globals.css       # Tailwind base styles
│   └── lib/
│       └── supabaseClient.ts # Supabase client singleton
├── supabase/
│   └── migrations/
│       └── 001_init.sql      # DB schema
├── .env.local                # Local env vars (not committed)
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```
