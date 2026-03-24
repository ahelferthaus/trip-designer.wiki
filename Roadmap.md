# Roadmap

## Phase 1 — Core Loop ✅ COMPLETE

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
- [x] GitHub repo + full wiki documentation

---

## Phase 2 — Real Content & Polish ✅ COMPLETE

Make the itinerary feel real — photos, links, refinement, maps.

- [x] **Lodging links** — Airbnb, VRBO, Hotels.com, Expedia (with check-in/out dates)
- [x] **Flights link** — Google Flights (destination + travel dates)
- [x] **Activity links** — Wikipedia, Google Maps, Viator, Rome2Rio, Booking.com
- [x] **Hidden gems** — AI generates one per day (local secrets, non-touristy tips)
- [x] **AI refinement** — natural language prompt: "make Day 2 more relaxed"
- [x] **Interactive map** — Leaflet + OpenStreetMap, numbered markers, route polyline
- [x] **Multi-LLM fallback** — GPT-4o → Claude → Gemini auto-rotation
- [x] **Settings page** — AI provider status, passcode changer, theme link
- [x] **Google Images** — "📷 See photos" link per activity (zero API key)

---

## Phase 3 — Collab Layer ✅ COMPLETE

The differentiating feature. Multiple people, one itinerary.

- [x] **Supabase schema** — trips, trip_members, slot_selections tables
- [x] **Cloud trip persistence** — save to Supabase alongside localStorage
- [x] **Invite link** — share `/join/{invite_code}`, anyone can join
- [x] **Shared itinerary view** — real-time sync via Supabase subscriptions
- [x] **Simple login** — passcode → pick name from group
- [x] **Per-user selections** — saved separately per person
- [x] **Real-time voting** — live avatars showing who picked what
- [x] **Voting badges** — "3 voted" on each slot

---

## Phase 4 — Advanced Features 🎯 PLANNED

The genuinely novel stuff.

- [ ] **Split itineraries** — on any day, different activities for different subgroups. "Adrian and Tristan do the hiking trail. Nicola and Eloise do the cooking class. Everyone reunites for dinner."
- [ ] **Conflict detection** — flag known closures (museums closed Mondays), bad weather days, logistic issues (two things too far apart)
- [ ] **Budget tracking** — full per-person budget vs estimate dashboard. Flag overages.
- [ ] **Post-trip memory book** — after trip end date, auto-generate a shareable photo timeline from selected activities + uploaded photos
- [ ] **Trip templates** — save and reuse "Family beach trip" or "Couples city break" as a starting point
- [ ] **Multi-city trips** — multiple destinations, auto-handle travel days between them
- [ ] **Weather integration** — fetch historical/forecast weather per day, suggest indoor alternatives if rain
- [ ] **Native app** — Capacitor wrapper for iOS/Android app store distribution

---

## Recently Shipped (March 24, 2026)

**Interactive Map**
- Leaflet + OpenStreetMap (free, no API key)
- Numbered markers for each stop
- Dashed route polyline connecting locations
- Tap markers for activity popup
- Lazy-loaded for performance
- Collapsible section on itinerary page

**Booking Integration**
- Lodging: Airbnb, VRBO, Hotels.com, Expedia (all with dates)
- Flights: Google Flights (destination + dates)
- Activities: Wikipedia, Maps, Viator, Rome2Rio

**AI Improvements**
- Multi-LLM fallback (GPT-4o → Claude → Gemini)
- AI refinement (edit itinerary via natural language)
- Hidden gems section per day

**Collaboration**
- Supabase cloud trips with invite links
- Real-time voting across all connected users
- Simple passcode-based login

---

## Technical Debt / Cleanup

- [ ] Extract intake steps into individual components under `src/components/intake/`
- [ ] Add Vitest unit tests for `generateItinerary`, `refineItinerary`, `llmClient`
- [ ] Error boundary at the router level
- [ ] Proper loading skeletons instead of spinners
- [ ] Service worker for offline support (PWA)
- [ ] Push notifications for trip invites (Phase 3+)
