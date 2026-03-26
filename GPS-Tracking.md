# GPS Trip Logging

Record your actual route during a trip — like Strava for travel.

## Architecture

### Two Modes

**Browser/PWA Mode (Phase 7a — build first)**
- Uses `navigator.geolocation.watchPosition()`
- Works while tab is open and in foreground
- Good for: walking tours, day hikes, city exploration
- Accuracy: ~10m with GPS, ~100m with cell towers
- No native app required

**Native/Capacitor Mode (Phase 7b — requires iOS wrapper)**
- Uses `@capacitor-community/background-geolocation` plugin
- Works with screen off, app in background
- Required for: all-day tracking, multi-day trips
- Battery impact: ~5-10% per day at 30-second intervals
- Requires Capacitor build + Xcode

## Data Model

**`trip_gps_tracks`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| day_number | int | Which day of the trip |
| user_id | uuid (FK → auth.users) | Who recorded |
| geojson | jsonb | GeoJSON LineString |
| stats | jsonb | { distance_km, elevation_m, duration_min, avg_speed_kmh } |
| started_at | timestamptz | |
| ended_at | timestamptz | |

### GeoJSON Format
```json
{
  "type": "LineString",
  "coordinates": [
    [lng, lat, elevation, timestamp],
    [lng, lat, elevation, timestamp],
    ...
  ]
}
```

## Recording Flow

1. User opens itinerary page, taps **"Start Recording"** button
2. Request location permission (once)
3. GPS positions collected every 10-30 seconds
4. Positions buffered in memory + IndexedDB (offline resilience)
5. Live polyline drawn on map as positions come in
6. User taps **"Stop"** (or auto-stop at midnight for day boundary)
7. Client computes stats (distance via Haversine, elevation delta, duration)
8. Save track to Supabase `trip_gps_tracks`
9. Track appears on trip map for all members

## Battery & Accuracy Settings

| Setting | Value | Trade-off |
|---------|-------|-----------|
| High accuracy | 10s interval | Best tracks, ~10% battery/day |
| Balanced | 30s interval | Good tracks, ~5% battery/day |
| Low power | 60s interval | Rough tracks, ~2% battery/day |

User picks in Settings. Default: Balanced.

## Stats Computation

All computed client-side during/after recording:

- **Distance**: Haversine formula between consecutive points, summed
- **Elevation gain**: Sum of positive altitude deltas
- **Duration**: Last timestamp minus first timestamp
- **Average speed**: Distance / duration

## Manual Import

- GPX file upload (stretch goal)
- Parse GPX XML → extract `<trkpt>` coordinates → convert to GeoJSON
- Useful for users who recorded with another app

## Trip Preview Animation

Requires **Google Maps JavaScript API** (needs `VITE_GOOGLE_MAPS_KEY`).

### How It Works
1. Load day's GeoJSON polyline
2. Create a Google Maps `Polyline` with the full path (hidden initially)
3. Animate: progressively reveal the polyline + move a circle marker along it
4. Use `requestAnimationFrame` for smooth 60fps animation
5. Playback controls: play/pause, 1x/2x/5x speed, day picker
6. Timeline scrubber synced with map position

### Elevation Profile
- Chart.js (or lightweight alternative) below the map
- X-axis: distance. Y-axis: elevation
- Highlight current position during playback
- Synced with map animation

### Photo Waypoints (stretch)
- Attach photos to GPS coordinates during recording
- Show photo thumbnails along the route
- Tap to view full photo in lightbox

## AllTrails-style Day Cards

Each day of the trip gets a preview card showing:
- Mini map with the day's polyline
- Moving dot animation (auto-plays on scroll-into-view)
- Stats: distance, elevation, duration
- Key stops labeled on the polyline

These cards appear on the trip summary page and in public trip listings.
