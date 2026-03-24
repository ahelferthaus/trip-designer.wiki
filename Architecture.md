# Architecture

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Framework | React 19 + TypeScript | Type safety, component model |
| Build tool | Vite 8 | Fast HMR, modern ESM |
| Styling | Tailwind CSS v4 | Utility-first, no runtime |
| Routing | React Router v7 | Standard SPA routing |
| State | React Context | Lightweight, no extra dep for Phase 1 |
| AI | OpenAI GPT-4o | Best structured JSON output |
| Backend (Phase 3) | Supabase | Real-time, auth, Postgres — all in one |
| Deploy (planned) | Vercel | Zero-config, edge CDN |

## Folder Structure

```
trip-designer/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.tsx                  # Root: providers + router
│   ├── main.tsx                 # Entry point
│   ├── index.css                # Tailwind + CSS custom properties (theme vars)
│   │
│   ├── lib/
│   │   ├── types.ts             # All TypeScript interfaces (data model)
│   │   ├── themes.ts            # 10 Wes Anderson theme definitions
│   │   ├── generateItinerary.ts # GPT-4o prompt + structured JSON parser
│   │   ├── openai.ts            # OpenAI client init
│   │   └── supabase.ts          # Supabase client init
│   │
│   ├── store/
│   │   ├── tripStore.ts         # Intake form state (React Context)
│   │   ├── itineraryStore.ts    # Generated itinerary + loading/error state
│   │   └── themeStore.ts        # Active theme + localStorage persistence
│   │
│   ├── pages/
│   │   ├── HomePage.tsx         # Landing page + theme button
│   │   ├── IntakePage.tsx       # 6-step intake wizard
│   │   ├── ItineraryPage.tsx    # Generated itinerary display + option selection
│   │   └── ThemePage.tsx        # Wes Anderson theme picker
│   │
│   └── components/
│       ├── intake/              # (Phase 2: extracted intake step components)
│       ├── itinerary/           # (Phase 2: extracted itinerary card components)
│       └── ui/                  # (Phase 2: shared Button, Card, Badge primitives)
│
├── .env                         # Local keys — gitignored
├── .env.example                 # Key template — committed
├── index.html                   # PWA meta tags, viewport-fit=cover
├── vite.config.ts               # Vite + Tailwind v4 plugin
└── tsconfig.app.json            # strict TypeScript config
```

## Data Flow

```
User fills intake wizard
        ↓
IntakePage collects IntakeFormData
        ↓
"Build my trip" → navigate to /itinerary immediately
        ↓
generateItinerary(form) called in background
        ↓
OpenAI GPT-4o → structured JSON (Trip → Days → Slots → Options)
        ↓
itineraryStore.setItinerary(result)
        ↓
ItineraryPage re-renders with real data (replaces spinner)
```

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

## Theme System (CSS Variables)

All colors are injected as CSS custom properties on `document.documentElement` when the theme changes. Components use `style={{ color: "var(--td-label)" }}` etc. — no Tailwind color classes for themed elements.

Variables:
```
--td-bg          Page background
--td-card        Card/surface background
--td-accent      Primary action color (buttons, checkmarks, progress)
--td-accent-text Text on accent color
--td-label       Primary text
--td-secondary   Secondary/muted text
--td-separator   Dividers and borders
--td-fill        Inactive fills (disabled buttons, progress track)
--td-nav-bg      Navigation bar background
```
