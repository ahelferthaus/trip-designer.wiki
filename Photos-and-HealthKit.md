# Photos & HealthKit

## Per-Activity Photos

Each activity slot supports one photo per trip member — so a 4-person trip at a morning breakfast slot can have up to 4 photos.

### Data Model

**`trip_photos`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| slot_id | text | Which time slot |
| user_id | uuid (FK → auth.users) | Who took it |
| photo_url | text | Supabase Storage URL |
| caption | text | Optional |
| taken_at | timestamptz | EXIF or upload time |
| created_at | timestamptz | |
| UNIQUE | (trip_id, slot_id, user_id) | One photo per person per slot |

### Capture Flow

1. On ItineraryPage, each activity slot shows a camera icon
2. Tap → opens native camera (Capacitor Camera plugin) or file picker (web fallback)
3. Photo uploaded to Supabase Storage bucket (`trip-photos/{tripId}/{slotId}/{userId}.jpg`)
4. Row inserted into `trip_photos` with the storage URL
5. Thumbnail appears inline on the activity card
6. Tap thumbnail → full-screen lightbox with swipe between all photos for that slot

### Photo Gallery

- Per-day photo strip: horizontal scroll of all photos taken that day
- Per-slot: small avatar-sized thumbnails next to each activity (tap to expand)
- Trip summary: grid of all photos across the trip
- Published trips show photos in the public detail view

### Platform Support

| Platform | Camera | Gallery Pick | Upload |
|----------|--------|-------------|--------|
| iOS (Capacitor) | Native camera via `@capacitor/camera` | Yes | Supabase Storage |
| Web/PWA | `<input type="file" accept="image/*" capture="environment">` | Yes | Supabase Storage |
| Android (Capacitor) | Same plugin | Yes | Same |

### Storage

- Supabase Storage bucket: `trip-photos` (public read, auth write)
- Images auto-resized client-side before upload (max 1200px wide, JPEG 80% quality)
- Thumbnails: CSS `object-fit: cover` at display time (no server-side resize needed initially)

---

## HealthKit Integration (Steps Per Day)

Track daily step counts during the trip. Only available on iOS with Capacitor.

### Data Model

**`trip_daily_stats`**
| Column | Type | Notes |
|--------|------|-------|
| trip_id | uuid (FK → trips) | PK with user_id + date |
| user_id | uuid (FK → auth.users) | |
| date | date | Which day |
| steps | int | Step count |
| distance_km | float | Walking distance |
| floors_climbed | int | Flights of stairs |
| active_minutes | int | Move minutes |
| synced_at | timestamptz | Last sync time |
| PRIMARY KEY | (trip_id, user_id, date) | |

### Sync Flow

1. User enables "Track Steps" in Settings (requests HealthKit permission)
2. Capacitor HealthKit plugin (`@nickreid/capacitor-health`) reads daily step data
3. On trip days, automatically sync steps at midnight or on app open
4. Steps stored in `trip_daily_stats`
5. Display on itinerary: per-day stats card showing steps + distance
6. Leaderboard: who walked the most each day (fun group competition)

### Display

- **Per-day card** at the top of each day section:
  ```
  🚶 12,847 steps · 8.2 km · 14 floors
  ```
- **Trip total** in the trip summary:
  ```
  📊 Trip Stats: 87,432 steps · 56.1 km over 7 days
  ```
- **Group leaderboard** (optional, fun):
  ```
  👑 Sarah: 15,203 steps  |  🥈 Mike: 12,847  |  🥉 Alex: 9,432
  ```

### Platform Constraints

| Feature | iOS (Capacitor) | Web/PWA | Android |
|---------|----------------|---------|---------|
| Step count | HealthKit | Not available | Google Fit (future) |
| Auto-sync | Background app refresh | Manual only | Background (future) |
| Permission | HealthKit authorization prompt | N/A | Google Fit OAuth |

HealthKit is iOS-only. On web/PWA, the steps section simply doesn't show. Future: add Google Fit for Android via Capacitor plugin.

---

## Implementation Order

1. **Photos (web)** — `<input type="file" capture>` + Supabase Storage. Works on all platforms now.
2. **Photos (native)** — `@capacitor/camera` plugin when Capacitor wrapper is built.
3. **HealthKit** — Requires Capacitor iOS wrapper. Build after native app is ready.
4. **Google Fit** — Future Android support.
