# Op Finder

Web platform that aggregates educational and professional opportunities (grants, internships, scholarships, hackathons, fellowships) for students and young professionals in Kazakhstan and Central Asia.

Production: https://op-finder.online

## Stack

- **Frontend** — React 18 + Vite, TailwindCSS, shadcn/ui, react-router
- **Backend** — Supabase (Postgres, Auth, RLS, Storage, Edge Functions)
- **AI inference** — Cloudflare Workers AI (Llama 3.3 70B, bge-m3 embeddings)
- **Email** — Resend
- **Hosting** — Cloudflare Pages (frontend), Supabase (backend), Fly.io (Telegram worker)

## Layout

```
src/
  api/            Supabase client + thin entity wrappers
  components/     Reusable UI (incl. mobile/ subset for <768px)
  hooks/          Shared React hooks
  lib/            i18n, categories, date utils
  pages/          Route components
supabase/
  migrations/     SQL migrations (run in order)
  functions/      Edge Functions (Deno)
public/           Static assets
```

## Local development

```bash
npm install
cp .env.example .env.local   # fill VITE_SUPABASE_URL + VITE_SUPABASE_ANON_KEY
npm run dev
```

Open http://localhost:5173.

## Database

1. Create a Supabase project: https://supabase.com → New project.
2. Open SQL Editor and run the migrations from `supabase/migrations/` in order
   (`001_schema.sql`, `002_platform_features.sql`, …).
3. Enable Storage and create a public bucket named `files`.
4. (Optional) Authentication → Providers → enable Google OAuth.

## Edge functions

```bash
npm install -g supabase
supabase login
supabase link --project-ref YOUR_PROJECT_REF

supabase secrets set \
  CLOUDFLARE_ACCOUNT_ID=... \
  CLOUDFLARE_API_TOKEN=... \
  RESEND_API_KEY=...

supabase functions deploy invoke-llm
supabase functions deploy discover-events
supabase functions deploy embed-backfill
supabase functions deploy translate-content
supabase functions deploy send-email
supabase functions deploy weekly-digest
supabase functions deploy notify-new-event
supabase functions deploy telegram-webhook
```

## Build & deploy

```bash
npm run build        # output to dist/
```

Connect the repository to Cloudflare Pages (build command `npm run build`,
output directory `dist`) and set `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY`
under Settings → Environment variables. Pushes to `main` deploy automatically.

## Quality

```bash
npm run lint
npm run typecheck
```

## License

Proprietary. All rights reserved.
