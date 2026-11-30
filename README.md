# DISAPPEAR — A Digital Escape Experience

A premium, immersive digital escape platform where users can disconnect from the noise, explore their thoughts, express themselves, and enjoy a private online space.

Built with Next.js, React, TypeScript, Tailwind CSS, Supabase, Framer Motion, and the Anthropic Claude API.

## Features

- **Landing page** — animated logo, cinematic hero, featured experiences, manifesto.
- **Authentication** — sign up, login, logout, forgot password. Email/password via Supabase Auth.
- **Personal dashboard** — mood check-in, daily challenge, recommendations, recent activity, quick tools.
- **AI Companion** — a gentle reflective chat partner powered by Anthropic Claude (with a built-in local fallback engine when no API key is configured). Conversations can be saved.
- **Anonymous Wall** — post thoughts, confessions, and stories anonymously. React and report. No account information is ever exposed.
- **Personal Journal** — private entries with mood tags, search, and date grouping. Only the owner can read them.
- **Explore** — daily challenges, mood-based experience recommendations, random escape generator, daily mystery, prompt well.
- **Memory Vault** — pin and color-code meaningful moments.
- **Escape Mode** — a distraction-free immersive breathing interface with a customizable disappear timer.
- **Midnight Mode** — a deeper nighttime visual theme, toggled from the nav bar or settings.
- **Interactive experiences** — ocean breathing, the void, night sky, word flow, color-of-now.
- **Settings** — edit profile, change password, privacy controls, notification preferences, theme, delete account.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 13 (App Router) |
| Language | TypeScript |
| Styling | Tailwind CSS + custom design system |
| Animations | Framer Motion |
| Icons | Lucide React |
| Database + Auth | Supabase (PostgreSQL + RLS) |
| AI | Anthropic Claude API (server-side route) |

## Getting started (local)

```bash
npm install
cp .env.example .env.local
# Fill in ANTHROPIC_API_KEY and the Supabase vars (NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY)
npm run build   # must pass without errors
npm run start   # open http://localhost:3000
```

The dev server also works: `npm run dev`.

## Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `ANTHROPIC_API_KEY` | For AI chat | Server-side key for the Companion. Without it, a local reflective engine is used. |
| `ANTHROPIC_MODEL` | No | Override the Claude model. Defaults to `claude-sonnet-4-20250514`. |
| `NEXT_PUBLIC_SUPABASE_URL` | For accounts/data | Supabase project URL. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | For accounts/data | Supabase anon public key. |
| `SUPABASE_SERVICE_ROLE_KEY` | For account deletion | Server-only. Never expose in frontend code. |
| `NEXT_PUBLIC_SITE_URL` | No | Used for OpenGraph metadata. Defaults to localhost. |

## Database setup

The SQL migrations are in `supabase/migrations/`. They create all tables with Row Level Security enabled:

- `profiles` — user profile (display name, avatar, bio, preferences)
- `journal_entries` — private journal entries (owner-scoped)
- `anonymous_posts` — public anonymous wall posts (no user_id, intentionally)
- `saved_activities` — bookmarked experiences (owner-scoped)
- `memory_vault` — pinned memories (owner-scoped)
- `ai_conversations` — saved AI companion chats (owner-scoped)
- `mood_logs` — daily mood check-ins (owner-scoped)
- `daily_progress` — challenge completion + escape timer tracking (owner-scoped)

All owner-scoped tables use `user_id` defaulting to `auth.uid()` and four RLS policies (SELECT/INSERT/UPDATE/DELETE) scoped to the authenticated owner. The anonymous wall has public read/write with column-restricted updates (only reactions and the report flag can be mutated).

**On a fresh Supabase project:** run both migration files in order via the SQL Editor.

## Security

- API keys live only in environment variables — never in frontend code.
- The Anthropic API key is used exclusively in the server-side `/api/chat` route.
- Row Level Security is enabled on every table; users can only access their own private records.
- Anonymous wall posts have no `user_id` column — true anonymity with no link to accounts.
- Account deletion requires the service role key (server-side only).
- All forms validate input on the client; the database enforces ownership via RLS.

## Deployment (Vercel)

1. Push to GitHub.
2. Import the repo on Vercel (framework auto-detected as Next.js).
3. Add environment variables in the Vercel dashboard (same as `.env.example`).
4. Deploy. Set `NEXT_PUBLIC_SITE_URL` to your Vercel URL after the first deploy.
5. In Supabase: Authentication -> URL Configuration -> set Site URL to your Vercel URL.

## Project structure

```
app/
  layout.tsx              # Root layout (fonts, providers, metadata)
  page.tsx                # Landing page
  middleware.ts           # Supabase session cookie refresh
  api/chat/route.ts       # AI companion (Anthropic, server-side)
  login/ signup/ forgot-password/
  wall/                   # Anonymous wall (public)
  explore/                # Explore section (public)
  experience/[key]/       # Interactive experience pages
  (app)/                  # Authenticated route group
    layout.tsx            # App shell (nav + background)
    dashboard/ companion/ journal/ vault/ escape/ settings/
components/shared/        # Reusable UI (nav, footer, backgrounds, logo, etc.)
lib/                      # Supabase client, auth context, types, content, companion engine
supabase/migrations/      # SQL schema + RLS policies
```

## License

Personal project. Built for those who need to disappear sometimes.
