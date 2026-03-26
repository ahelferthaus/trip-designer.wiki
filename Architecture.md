# Architecture

## Tech Stack

| Layer | Tech | Notes |
|-------|------|-------|
| Frontend | React 18 + TypeScript | Strict mode, no class components |
| Build | Vite 8 | Fast HMR, optimized production builds |
| Styling | Tailwind CSS v4 | Utility-first, CSS variable theming |
| Router | React Router v7 | Client-side routing |
| State | React Context | Lightweight stores (auth, trip, itinerary, theme) |
| Maps | Google Maps Embed | No API key required, instant load |
| AI | OpenAI GPT-4o / Claude / Gemini | Priority fallback chain |
| Backend | Supabase | Postgres, Auth, Realtime, Edge Functions |
| Hosting | Vercel | Serverless API routes for secure AI calls |

## State Management

Four React Context stores:

- **authStore** — Supabase auth user + user profile. Fetches/creates profile on auth state change.
- **tripStore** — Intake form state (destination, dates, group, budget, vibes, notes).
- **itineraryStore** — Generated itinerary + cloud trip info. Auto-saves to localStorage.
- **themeStore** — Active theme. Sets CSS custom properties on `<html>`.

## Data Flow

### Authenticated User
```
localStorage (cache) + Supabase (source of truth)
↕ merge on load via loadMergedTrips()
↕ migrate orphaned local trips on first login
```

### Anonymous User
```
localStorage only (no account needed)
```

### Real-time Collaboration
```
User action → Supabase table upsert → Realtime broadcast → all clients refresh
```

Tables with real-time: `slot_selections`, `trip_custom_options`, `trip_moments`, `trip_booked_slots`

## Multi-LLM Fallback

`llmClient.ts` tries providers in order: OpenAI GPT-4o → Anthropic Claude → Google Gemini.

- On Vercel: uses server-side keys via `/api/generate` and `/api/refine`
- Locally: uses `VITE_*` client-side keys as fallback
- If one provider fails (rate limit, network), automatically tries the next

## Maps Architecture

Replaced Leaflet + Nominatim geocoding (slow, rate-limited) with:

- **Google Maps Embed iframe** — Centered on destination, instant load, no API key
- **Per-activity links** — Each activity links to Google Maps search
- **Day filter pills** — Filter activities by day number
- **Full route button** — Opens Google Maps Directions with waypoints

## Security

- AI API keys stored as Vercel environment variables (no `VITE_` prefix = server-side only)
- Supabase anon key is safe to expose (RLS protects data)
- User-scoped tables (profiles, partners) use `auth.uid()` RLS
- Trip-scoped tables use public RLS (passcode protects access at the app level)
