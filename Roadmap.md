# Roadmap

## Phase 1 ✅ — Core AI + Mobile UI
- 6-step intake wizard (destination, dates, group, budget, vibes, notes)
- GPT-4o itinerary generation with structured JSON output
- Mobile-first iOS-native design
- localStorage persistence
- Day-by-day itinerary view with per-user selections

## Phase 2 ✅ — Links, Refinement, Maps
- Activity booking links (Wikipedia, Google Maps, Viator, Rome2Rio)
- Lodging links (Airbnb, VRBO, Hotels.com, Expedia with dates)
- Google Flights link with destination + dates
- AI refinement ("make Day 2 more relaxed")
- Hidden gems per day
- Interactive map (now Google Maps embed)

## Phase 3 ✅ — Collaboration
- Supabase backend (Postgres + Auth + Realtime)
- Cloud trip storage with invite codes
- Passcode-based group login
- Real-time voting with live sync
- Share via invite link
- Per-user selections with avatar bubbles

## Phase 4 ✅ — Profiles, Persistence, Write-ins, Booking
- User profiles with display name + avatar (initials/emoji)
- Trips tied to auth account, persist across devices
- Local trip migration to cloud on first login
- Travel partner presets + named groups
- Group preset picker in intake
- Write-in options per slot (dedicated table, real-time)
- "Book this" to lock a slot to one option
- Most Memorable Moment per person
- Email invitations with token auto-accept
- Google Maps embed (replaced Leaflet + Nominatim)
- Fixed nav header visibility, category tab filtering
- Voter avatar bubbles showing immediately

## Phase 5 🎯 — iOS Native Wrapper + Polish
- Capacitor iOS wrapper for App Store
- Camera integration for trip photos
- HealthKit step counter integration
- Post-trip memory book / PDF export
- Push notifications for trip updates
- Offline mode with sync-on-reconnect
- Split itineraries (different plans for subgroups, reunite for dinner)
- Conflict detection (two people booked different options)
