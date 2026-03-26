# Public Trips & Discovery

Browse and clone itineraries that other travelers have taken.

## Publishing Flow

1. Trip owner opens a completed trip
2. Taps **"Publish"** in trip settings/share menu
3. Adds optional details:
   - Description (1-2 sentences about the trip)
   - Tags/keywords (e.g. "beach", "honeymoon", "solo travel")
   - Cover photo (upload or pick from trip photos)
4. Selects visibility: **Public** (searchable) or **Friends Only**
5. Trip appears on `/explore` and in followers' feeds

## Data Model Changes

Add to `trips` table:
| Column | Type | Default | Notes |
|--------|------|---------|-------|
| is_published | boolean | false | Opt-in publishing |
| visibility | text | 'private' | 'public', 'friends', 'private' |
| description | text | '' | Short trip summary |
| tags | text[] | '{}' | Searchable keywords |
| cover_photo_url | text | null | Cover image |
| view_count | int | 0 | Incremented on view |
| clone_count | int | 0 | Incremented on clone |

**`trip_reviews`** (new table)
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| user_id | uuid (FK → auth.users) | |
| rating | int | 1-5 stars |
| body | text | Optional review text |
| created_at | timestamptz | |
| UNIQUE | (trip_id, user_id) | One review per user per trip |

## Search & Browse

### /explore Page
- **Search bar**: Full-text search on destination + description + tags
- **Filters**: Duration (1-3 days, 4-7, 7+), budget level, vibes, destination region
- **Sort**: Newest, most cloned, highest rated, most viewed
- **Trip cards**: Cover photo, title, destination, duration, rating stars, clone count, avatar of creator

### Supabase Full-Text Search
```sql
-- Add search index
ALTER TABLE trips ADD COLUMN search_vector tsvector
  GENERATED ALWAYS AS (
    to_tsvector('english', coalesce(title, '') || ' ' ||
    coalesce(destination, '') || ' ' ||
    coalesce(description, '') || ' ' ||
    coalesce(array_to_string(tags, ' '), ''))
  ) STORED;

CREATE INDEX trips_search_idx ON trips USING gin(search_vector);

-- Query
SELECT * FROM trips
WHERE is_published = true
  AND visibility = 'public'
  AND search_vector @@ plainto_tsquery('english', :query)
ORDER BY clone_count DESC
LIMIT 20;
```

## Clone Flow

1. User finds a public trip on `/explore`
2. Taps **"Clone this trip"**
3. System creates a new trip with:
   - Same `form_data` (destination, dates can be edited later)
   - Same `itinerary_data` (full itinerary copied)
   - New `id`, `invite_code`
   - `user_id` = current user
   - `created_by` = current user's display name
4. Original trip's `clone_count` increments
5. User redirected to their new trip (can refine with AI, change dates, etc.)

## Trip Detail Page (Public View)

Route: `/trip/:tripId` (new page, read-only public view)

Shows:
- Cover photo + title + destination + dates
- Creator avatar + name
- Rating stars + review count
- Clone count + view count
- Day-by-day itinerary (read-only, no voting)
- GPS track preview (if available)
- Comments section
- "Clone this trip" CTA
- Reviews section

## Privacy & Safety

- Publishing is always opt-in (trips are private by default)
- Published trips show creator's display name + avatar (not email)
- Users can unpublish at any time
- Report button on public trips (for inappropriate content)
- No personal data exposed beyond display name + avatar
