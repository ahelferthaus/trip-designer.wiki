# Roadmap

## Phase 1 — Core Loop ✅ Built

The end-to-end single-user experience works.

- [x] Vite + React + TypeScript + Tailwind v4 scaffold
- [x] Full TypeScript data model (`src/lib/types.ts`)
- [x] 6-step intake wizard (destination, dates, group, budget, vibe, notes)
- [x] GPT-4o itinerary generation — structured JSON, day → slot → option
- [x] Itinerary display with option selection (tap to pick)
- [x] Running cost estimate per person
- [x] Wes Anderson theme switcher (10 palettes + iOS default, localStorage persistent)
- [x] iOS-native styling: SF Pro font, iOS blue, grouped lists, active states
- [x] PWA-ready: viewport-fit=cover, safe area insets, apple-mobile-web-app-capable
- [x] GitHub repo

---

## Phase 2 — Real Content & Polish

Make the itinerary feel real — photos, links, refinement.

- [ ] **Photos** — after generation, enrich each `ActivityOption.photo_url` via Unsplash API or Google Places Photos
- [ ] **Booking links** — populate `booking_url` with deep links to Viator, OpenTable, Google Maps
- [ ] **Weather context** — fetch historical/forecast weather per day (Open-Meteo, no key required) and annotate slots
- [ ] **AI refinement** — natural language prompt on the itinerary page: "make Day 2 more relaxed", "add a kid-friendly morning"
- [ ] **Streaming generation** — show days as they stream in rather than waiting for full response
- [ ] **Google Places autocomplete** — Step 1 of intake: real place lookup with lat/lng
- [ ] **Share itinerary** — generate a read-only shareable link (no auth required)
- [ ] **PWA manifest** — proper icon, splash screen, installable

---

## Phase 3 — Collab Layer

The differentiating feature. Multiple people, one itinerary.

- [ ] **Supabase auth** — email magic link or Google OAuth
- [ ] **Trip persistence** — save trips to Supabase Postgres (full schema)
- [ ] **Invite link** — share `/trip/:invite_code`, anyone can join
- [ ] **Shared itinerary view** — real-time sync via Supabase subscriptions
- [ ] **Voting** — thumbs up/down per activity option per member
- [ ] **Vote resolution** — highest vote wins slot; tie goes to AI tiebreak
- [ ] **Going / not going** — per member per day attendance (`Attendance` table)
- [ ] **Itinerary adapts** — slots show only relevant options based on who's attending

---

## Phase 4 — Advanced Features

The genuinely novel stuff.

- [ ] **Split itineraries** — on any day, different activities for different subgroups. "Adrian and Tristan do the hiking trail. Nicola and Eloise do the cooking class. Everyone reunites for dinner."
- [ ] **Conflict detection** — flag known closures (museums closed Mondays), bad weather days, logistic issues (two things too far apart)
- [ ] **Budget tracking** — full per-person budget vs estimate dashboard. Flag overages.
- [ ] **Post-trip memory book** — after trip end date, auto-generate a shareable photo timeline from selected activities + uploaded photos
- [ ] **Trip templates** — save and reuse "Family beach trip" or "Couples city break" as a starting point
- [ ] **Multi-city trips** — multiple destinations, auto-handle travel days between them

---

## Technical Debt / Cleanup

- [ ] Extract intake steps into individual components under `src/components/intake/`
- [ ] Extract itinerary card into `src/components/itinerary/ActivityCard.tsx`
- [ ] Add shared UI primitives to `src/components/ui/` (Button, Card, Badge)
- [ ] Move OpenAI calls to Supabase Edge Function (remove browser-exposed API key)
- [ ] Add Vitest unit tests for `generateItinerary` and data model utilities
- [ ] Error boundary at the router level
- [ ] Proper loading skeletons instead of spinner
