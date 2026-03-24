# Environment & Setup

## Prerequisites

- Node.js 18+
- npm 9+
- A Supabase account (free tier is fine for Phase 1–2)
- An OpenAI API key with GPT-4o access

## Local Setup

```bash
# Clone the repo
git clone https://github.com/ahelferthaus/trip-designer.git
cd trip-designer

# Install dependencies
npm install

# Copy env template
cp .env.example .env
```

Open `.env` and fill in your keys (see below).

```bash
# Start dev server
npm run dev
```

App runs at [http://localhost:5173](http://localhost:5173).

## Environment Variables

All keys live in `.env` — this file is gitignored and never committed.

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key-here
OPENAI_API_KEY=sk-...
VITE_OPENAI_API_KEY=sk-...
```

### Why two OpenAI keys?

- `OPENAI_API_KEY` — used by server-side tooling (if any)
- `VITE_OPENAI_API_KEY` — the Vite-prefixed version exposed to the browser bundle

Vite only exposes variables prefixed with `VITE_` to client-side code. The OpenAI client in `src/lib/openai.ts` reads `import.meta.env.VITE_OPENAI_API_KEY`.

> ⚠️ **Note:** Exposing an OpenAI key in a browser bundle means it's visible in the client. For production, route OpenAI calls through a backend (Supabase Edge Function or a simple API route). For local development and testing, this is fine.

## Supabase Setup

### Phase 1 (current)
Supabase is wired up (client initialized) but not yet used. The database schema hasn't been created yet — all state is in-memory React Context.

### Phase 3 (collab layer)
You'll need to run the following in the Supabase SQL editor:

```sql
-- Full schema coming in Phase 3 wiki page
-- Tables: trips, trip_days, activity_slots, activity_options,
--         votes, attendance, trip_members
```

The Supabase project URL and anon key can be found in:
**Supabase Dashboard → Project Settings → API**

## Build Commands

```bash
npm run dev       # Dev server with HMR
npm run build     # Production build (TypeScript check + Vite bundle)
npm run preview   # Preview production build locally
npm run lint      # ESLint
```

## TypeScript Config

The project uses `verbatimModuleSyntax: true` (strict mode). This requires type-only imports to use `import type`:

```typescript
// ✅ Correct
import type { Trip } from "../lib/types";
import { useTripStore } from "../store/tripStore";

// ❌ Wrong — will fail build
import { Trip } from "../lib/types";
```

## Deployment (Vercel — recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Set env vars in Vercel dashboard or via CLI:
vercel env add VITE_SUPABASE_URL
vercel env add VITE_SUPABASE_ANON_KEY
vercel env add VITE_OPENAI_API_KEY
```

Vercel auto-detects Vite and sets the correct build command (`npm run build`) and output directory (`dist`).
