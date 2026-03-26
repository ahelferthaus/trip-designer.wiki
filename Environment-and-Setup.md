# Environment & Setup

## Prerequisites

- Node.js 18+
- A Supabase project ([supabase.com](https://supabase.com), free tier works)
- At least one AI API key

## Local Development

```bash
git clone https://github.com/ahelferthaus/trip-designer.git
cd trip-designer
npm install
```

Create `.env`:

```env
# Supabase
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key

# AI providers (at least one required; priority: OpenAI > Claude > Gemini)
VITE_OPENAI_API_KEY=sk-...
VITE_ANTHROPIC_API_KEY=sk-ant-...
VITE_GEMINI_API_KEY=AIza...
```

```bash
npm run dev
```

## Database Setup

### Full schema (new project)
Paste `supabase/schema.sql` into the Supabase SQL Editor, or:
```bash
psql $DATABASE_URL < supabase/schema.sql
```

### Incremental migrations (existing project)
```bash
psql $DATABASE_URL < supabase/migrations/001_user_features.sql
psql $DATABASE_URL < supabase/migrations/002_trip_extras.sql
```

### What the migrations add

**001_user_features.sql**:
- `user_profiles` — display name, avatar
- `travel_partners` — saved companions
- `partner_groups` — named groups
- `trip_invitations` — email invites
- `user_id` column on `trips` and `trip_members`

**002_trip_extras.sql**:
- `trip_custom_options` — write-in activities
- `trip_moments` — memorable moments
- `trip_booked_slots` — booked/confirmed options
- Realtime publication for all three

## Vercel Deployment

```bash
vercel --prod
```

### Environment Variables on Vercel

| Variable | Required | Notes |
|----------|----------|-------|
| `OPENAI_API_KEY` | Yes (one AI key) | Server-side, secure |
| `ANTHROPIC_API_KEY` | Optional | Server-side fallback |
| `GEMINI_API_KEY` | Optional | Server-side fallback |
| `VITE_SUPABASE_URL` | Yes (for collab) | Safe to expose |
| `VITE_SUPABASE_ANON_KEY` | Yes (for collab) | Safe to expose |

**Important**: Use `OPENAI_API_KEY` (no `VITE_` prefix) on Vercel. The `VITE_` prefix exposes keys to the browser. Server-side routes in `api/` access non-prefixed keys securely.

## Edge Functions

Deploy Supabase Edge Functions for email invitations:

```bash
supabase functions deploy send-trip-invite
```

Set `SITE_URL` in Supabase function secrets to your Vercel URL.

## Add to iPhone Home Screen

1. Open the Vercel URL in Safari
2. Tap **Share** → **Add to Home Screen**
3. Launches full-screen like a native app
