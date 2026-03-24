# Architecture

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Framework | React 19 + TypeScript | Type safety, component model |
| Build tool | Vite 8 | Fast HMR, modern ESM |
| Styling | Tailwind CSS v4 | Utility-first, no runtime |
| Routing | React Router v7 | Standard SPA routing |
| State | React Context | Lightweight, no extra dep for Phase 1–2 |
| Maps | Leaflet + react-leaflet + OpenStreetMap | Free, no API key, fully interactive |
| AI | OpenAI GPT-4o (primary), Claude/Gemini (fallback) | Best structured JSON + redundancy |
| Backend (Phase 3) | Supabase | Real-time, auth, Postgres — all in one |
| Geocoding | Nominatim (OpenStreetMap) | Free, no key needed |
| Deploy (planned) | Vercel | Zero-config, edge CDN |

---

## Folder Structure

```
trip-designer/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   └── itinerary/
│   │       └── ItineraryMap.tsx   # Interactive map (lazy-loaded)
│   │
│   ├── lib/
│   │   ├── types.ts               # All TypeScript interfaces
│   │   ├── themes.ts              # 10 Wes Anderson themes + iOS default
│   │   ├── generateItinerary.ts   # GPT-4o prompt + structured JSON parser
│   │   ├── refineItinerary.ts     # AI refinement (edit existing trip)
│   │   ├── llmClient.ts           # Multi-LLM fallback client
│   │   ├── geocode.ts             # Nominatim geocoding for maps
│   │   ├── activityLinks.ts       # Category-specific booking links
│   │   ├── lodgingLinks.ts        # Airbnb/VRBO/Hotels/Expedia links
│   │   ├── tripStorage.ts         # LocalStorage CRUD for trips
│   │   ├── userSession.ts         # Current user + per-user selections
│   │   ├── supabase.ts            # Supabase client init
│   │   └── supabaseTrips.ts       # Cloud trip CRUD + real-time subscriptions
│   │
│   ├── pages/
│   │   ├── HomePage.tsx           # Landing + feature cards + nav buttons
│   │   ├── IntakePage.tsx         # 6-step wizard
│   │   ├── ItineraryPage.tsx      # Full itinerary + map + voting + refinement
│   │   ├── TripsPage.tsx          # Saved trips list
│   │   ├── JoinPage.tsx           # Join shared trip via invite code
│   │   ├── ThemePage.tsx          # Color theme picker
│   │   └── SettingsPage.tsx       # AI providers, passcode, theme link
│   │
│   ├── store/
│   │   ├── tripStore.ts           # Intake form state
│   │   ├── itineraryStore.ts      # Generated itinerary + loading/error
│   │   └── themeStore.ts          # Active theme + CSS variable injection
│   │
│   └── App.tsx                    # Router + providers
│
├── supabase/
│   └── schema.sql                 # Postgres schema for cloud trips
│
├── .env                           # Local keys — gitignored
├── .env.example                   # Key template — committed
├── index.html                     # PWA meta tags, viewport-fit=cover
├── vite.config.ts                 # Vite + Tailwind v4 plugin
├── vercel.json                    # SPA rewrites for Vercel
└── tsconfig.app.json              # strict TypeScript config
```

---

## Data Flow

```
User fills intake wizard
        ↓
IntakePage collects IntakeFormData
        ↓
"Build my trip" → navigate to /itinerary immediately
        ↓
generateItinerary(form) called in background (via llmClient with fallback)
        ↓
LLM returns structured JSON (Trip → Days → Slots → Options)
        ↓
itineraryStore.setItinerary(result) + geocode for map markers
        ↓
ItineraryPage re-renders with real data
        ↓
Auto-save to localStorage AND Supabase (if configured)
        ↓
User selects activities → saves per-user selections
        ↓
If Supabase cloud: real-time sync across all connected users
```

---

## Provider Tree

```
<ThemeProvider>           ← CSS variables, localStorage
  <TripStoreProvider>     ← Intake form state
    <ItineraryStoreProvider>  ← Generated itinerary + loading/error
      <BrowserRouter>
        <Routes />
      </BrowserRouter>
    </ItineraryStoreProvider>
  </TripStoreProvider>
</ThemeProvider>
```

---

## Theme System (CSS Variables)

All colors are injected as CSS custom properties on `document.documentElement` when the theme changes:

```
--td-bg          Page background
--td-card        Card/surface background
--td-accent      Primary action color (buttons, checkmarks, progress)
--td-accent-text Text on accent color
--td-label       Primary text
--td-secondary   Secondary/muted text
--td-separator   Dividers and borders
--td-fill        Inactive fills (disabled states, progress track)
--td-nav-bg      Navigation bar background
```

Components use inline styles: `style={{ color: "var(--td-label)" }}`

No Tailwind color classes for theme-sensitive elements — this ensures instant repainting.

---

## Map Architecture

**Library**: Leaflet + react-leaflet + OpenStreetMap tiles

**Why not Google Maps?**
- Google Maps JS API requires billing-enabled key
- Leaflet is free, open-source, no key needed
- Full touch zoom/pan on mobile
- Custom numbered markers possible

**Geocoding**: Nominatim (OpenStreetMap's free geocoder)
- Rate limit: 1 request/second
- Implemented with 300ms delay between requests + in-memory caching
- Falls back gracefully if location not found

**Lazy Loading**: 
- Map component loaded via `React.lazy()` + `Suspense`
- Leaflet bundle (~150KB) only downloaded when user taps "🗺️ Trip Map"
- Keeps initial page load fast

**Features**:
- Numbered markers (1, 2, 3...) in day-specific colors
- Dashed polyline connecting all stops in itinerary order
- Popup on marker tap showing activity name
- Auto-fits bounds to show all points

---

## Multi-LLM Fallback

**Priority order**: GPT-4o → Claude → Gemini

**Why**: 
- OpenAI has best structured JSON output
- Rate limits happen; redundancy keeps app working
- Adrian already pays for Claude Max, Gemini Pro, ChatGPT Pro

**Implementation** (`src/lib/llmClient.ts`):
- Tries each provider in sequence
- Returns first successful response
- Throws only if all fail

**Usage**:
- `generateItinerary()` and `refineItinerary()` both use `callLLM()`
- No code changes needed to add/remove providers — just add/remove keys in `.env`

---

## Real-Time Collaboration (Supabase)

**Tables**:
- `trips` — cloud trip data + invite code
- `trip_members` — who's joined
- `slot_selections` — who picked what (upsert on each vote)

**Subscriptions**:
- `subscribeToSelections(tripId, callback)` — listens to postgres_changes on slot_selections
- Callback re-fetches all selections and updates UI

**Fallback**: If Supabase not configured (no URL/key), everything works locally via localStorage.

---

## Performance Notes

| Optimization | Why |
|-------------|-----|
| Lazy-loaded map | Leaflet is 150KB; only load if user opens map |
| CSS variables | Instant theme switching, no class re-gen |
| LocalStorage first | Works offline, zero latency |
| Nominatim caching | Don't re-geocode same location twice |
| Debounced geocoding | 300ms between requests respects rate limits |
