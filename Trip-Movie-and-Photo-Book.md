# Trip Movie & Photo Book

Post-trip features that turn your trip photos, locations, and moments into shareable media.

## Trip Movie (In-App Video Generator)

Auto-generate a trip highlight video from photos, locations, and memorable moments — no external app needed.

### How It Works

1. User taps "Create Trip Movie" on a completed trip
2. App assembles slides from:
   - Per-activity photos (from `trip_photos`)
   - Location names + destination text overlays
   - Memorable moments as quote slides
   - Map animation clips (polyline drawing if GPS tracks exist)
3. Each slide displays for 3-5 seconds with Ken Burns pan/zoom effect
4. Background music: user picks from 3-4 royalty-free ambient tracks (or muted)
5. Rendered client-side using Canvas + MediaRecorder API → exports as MP4
6. User can share via native share sheet or download

### Technical Approach

**No server-side rendering needed.** Everything happens in the browser:

- **Canvas API**: Draw each frame (photo + text overlay + transitions)
- **MediaRecorder API**: Capture canvas stream as webm/mp4
- **OffscreenCanvas** (where supported): Render frames without blocking UI
- **Transitions**: Crossfade between slides, text fade-in/out
- **Music**: Mix audio track via Web Audio API into the MediaRecorder stream

### Slide Types

| Slide | Content | Duration |
|-------|---------|----------|
| Title | Trip title + destination + dates | 4s |
| Day intro | "Day 1 — Exploring Split" | 3s |
| Activity photo | Full-bleed photo + activity name overlay | 4s |
| Map preview | Animated day route (if GPS track exists) | 5s |
| Moment quote | "Most memorable: ..." with avatar | 4s |
| Stats | Total steps, distance, places visited | 3s |
| Credits | "Made with VYBR" | 3s |

### Platform Support

| Platform | Export Format | Share |
|----------|-------------|-------|
| iOS Safari / Capacitor | MP4 (via MediaRecorder) | Native share sheet |
| Chrome / Edge | WebM or MP4 | Download + share |
| Firefox | WebM | Download |

### Future Enhancements
- Background music selection
- Custom slide ordering / drag-and-drop editor
- AI-generated narration (text-to-speech of moments)
- Direct upload to Instagram Reels / TikTok

---

## Photo Book (Print-on-Demand)

Turn the trip into a physical photo book that can be ordered and shipped.

### Approach Options

**Option A: Generate PDF + Partner Link**
1. App generates a print-ready PDF with:
   - Cover page (trip title, destination, cover photo)
   - Day-by-day pages (photos + activity names + locations)
   - Moments page (all memorable moments with avatars)
   - Stats page (steps, distance, places)
   - Back cover
2. User downloads PDF
3. App links to print partners (Shutterfly, Blurb, etc.) with instructions

**Option B: Direct API Integration**
- **Blurb API** (`blurb.com/api`) — Create photo books programmatically
- **Shutterfly** — No public API, but can deep-link to their book creator
- **Mixbook** — Partner API available for volume integrations
- **Lulu** — Print API (`api.lulu.com`) for custom books

**Recommended: Option A first** (PDF generation is self-contained), then add direct Blurb/Lulu API integration later.

### PDF Generation

Use **jsPDF** or **@react-pdf/renderer** to create the book:

```
Cover → Day 1 photos → Day 1 map → Day 2 photos → ... → Moments → Stats → Back
```

Each page: 8.5" x 11" or 8" x 8" (square, common for photo books).

### Data Sources

| Content | Source |
|---------|--------|
| Photos | `trip_photos` table (Supabase Storage URLs) |
| Activity names | `itinerary_data` from trip |
| Locations | Slot options with addresses |
| Moments | `trip_moments` table |
| Stats | `trip_daily_stats` (if HealthKit) or computed from GPS |
| Map images | Google Static Maps API screenshot per day |

### Pricing Model (Future)
- Free: PDF download (DIY print)
- Paid: Order through integrated print partner (VYBR takes referral fee or markup)

---

## Implementation Order

1. **Trip Movie** (Phase 11) — Canvas + MediaRecorder, works on all platforms now
2. **PDF Photo Book** (Phase 11) — jsPDF generation, download link
3. **Print Partner Integration** (Phase 12) — Blurb/Lulu API for direct ordering
4. **AI Narration** (stretch) — Text-to-speech over the video
