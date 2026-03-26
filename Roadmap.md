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

## Phase 5 🎯 — VYBR Rebrand + Public Trips
*See [VYBR Rebrand](VYBR-Rebrand) and [Public Trips](Public-Trips)*

- Rename VYBR → **VYBR** across codebase
- Public trip publishing (opt-in "Publish" toggle)
- Published trips table with searchable fields
- `/explore` page: browse + search public trips with filters
- "Clone this trip" to fork a public itinerary
- Trip ratings + reviews
- Supabase full-text search index
- Public trip detail page (read-only view)

## Phase 6 — Social Network
*See [Social Network](Social-Network)*

- Follow system (one-way follows, follow requests for private accounts)
- User public profiles (bio, trip count, follower/following counts)
- Activity feed: see friends' published trips, bookings, moments
- Comments on trips (threaded, one level deep)
- Like/react to published trips
- Privacy controls: public / friends-only / private per trip
- Profile pages with trip gallery
- `/feed`, `/profile/:id`, `/followers` pages

## Phase 7 — GPS Trip Logging
*See [GPS Tracking](GPS-Tracking)*

- Foreground GPS tracking via browser Geolocation API (works in PWA)
- Trip recording: start/pause/stop, store polyline as GeoJSON
- Per-day GPS tracks in `trip_gps_tracks` table
- Stats: distance walked, elevation, duration
- Live polyline on map during recording
- Capacitor iOS wrapper for background GPS
- Manual GPX file import

## Phase 8 — Trip Preview & Animation
*See [GPS Tracking](GPS-Tracking#trip-preview-animation)*

- Google Maps JavaScript API integration (requires API key)
- Animated trip preview: polyline draws day-by-day with moving dot
- Playback controls: play/pause, speed, day selector
- AllTrails-style day cards with mini-map + stats
- Elevation profile chart per day
- Photo waypoints on GPS coordinates
- Share preview as video/GIF (stretch)

## Phase 9 — Per-Activity Photos
*See [Photos & HealthKit](Photos-and-HealthKit)*

- One photo per person per activity slot (camera or gallery)
- Web: `<input type="file" accept="image/*" capture>` (works now)
- Native: `@capacitor/camera` plugin (after Capacitor wrapper)
- Supabase Storage bucket for photo uploads
- Inline thumbnails on activity cards
- Per-day photo strip + trip photo gallery
- Photos visible in published public trips

## Phase 10 — HealthKit & Fitness
*See [Photos & HealthKit](Photos-and-HealthKit)*

- Daily step count, distance, floors climbed via HealthKit (iOS)
- Per-day stats card on itinerary ("12,847 steps · 8.2 km")
- Trip total stats in summary
- Group step leaderboard (fun competition)
- Auto-sync on app open or midnight
- Requires Capacitor iOS wrapper
- Future: Google Fit for Android

## Phase 11 — Trip Movie & Photo Book
*See [Trip Movie & Photo Book](Trip-Movie-and-Photo-Book)*

- In-app trip video generator (Canvas + MediaRecorder API)
- Auto-assembled from photos, locations, moments, map animations
- Ken Burns effect, crossfade transitions, background music
- Export as MP4/WebM, share via native share sheet
- PDF photo book generator (jsPDF)
- Day-by-day layout with photos, maps, moments, stats
- Download as print-ready PDF

## Phase 12 — Print Partner & Advanced Media
*See [Trip Movie & Photo Book](Trip-Movie-and-Photo-Book)*

- Direct print-on-demand integration (Blurb/Lulu API)
- Order physical photo books from within the app
- AI-generated narration for trip videos (text-to-speech)
- Direct sharing to Instagram Reels / TikTok

## UI/UX Direction

**Target aesthetic: Polarsteps** — clean, photo-forward, spacious, travel-focused.

Principles:
- Generous white space, subtle shadows
- Typography hierarchy over emoji
- Accent color used sparingly (CTAs and highlights)
- Photo-forward trip cards on Explore and Profile
- Professional, not gamified (gamification exists in backend, shown minimally)

Gamification components (streaks, XP, badges, daily rewards) are built and available in `src/components/gamification/` and `src/store/gamificationStore.ts` but intentionally not prominent in the UI. They can be surfaced later in a dedicated "Achievements" page or subtle profile badge display.

### Snapchat Integration (Exploring)
Potential integration points:
- **Snap Kit Creative**: Share trip cards/stories to Snapchat
- **Snap Kit Login**: OAuth sign-in with Snapchat
- **Bitmoji Kit**: Use Bitmoji as avatar option
- **Snap Map**: Share trip locations to Snap Map

These require Snap Kit developer registration and approval. Planned for a future phase.
