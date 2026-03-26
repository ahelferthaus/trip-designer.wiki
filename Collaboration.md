# Collaboration

TripDesigner's collaboration features let a travel group plan together in real-time.

## How It Works

### Joining a Trip
1. Trip creator shares an invite link: `https://app.com/join/{invite_code}`
2. Recipient enters the trip passcode (default: 1234)
3. Selects their name from the group members list
4. Sees the full itinerary with everyone's votes

**Authenticated shortcut**: If signed in with Supabase auth, the passcode step is skipped automatically.

**Email invitations**: Trip owners can invite by email. The recipient gets a link with a token that auto-accepts if their email matches.

### Voting
- Each time slot (morning/afternoon/evening) has 2-3 AI-generated options
- Tap the circle next to an option to vote for it
- Your avatar bubble appears next to your chosen option
- Everyone's votes are visible in real-time
- Category tabs (Food, Sights, Adventure) filter options but keep the morning/afternoon/evening structure

### Write-in Options
- Every food/activity/adventure slot has a write-in form at the bottom
- Enter a title (and optional description) → tap "Add"
- The option appears for all trip members with a "write-in" badge and "Added by [name]"
- Write-ins can be voted on just like AI options
- Stored in the `trip_custom_options` table (not in itinerary JSON)

### Booking
- Any option (AI or write-in) has a "Book this" button
- Booking locks that option for the slot
- On the **Full Trip** tab, only booked options show (clean final itinerary)
- On category tabs, all options still show for reference
- Green "Booked" badge on confirmed options
- Stored in the `trip_booked_slots` table

### Most Memorable Moment
- Collapsible section on the itinerary page
- Each person writes their trip highlight
- All moments displayed with avatar + quote
- Stored in the `trip_moments` table

## Data Architecture

All collaborative data uses dedicated Supabase tables (not JSON blobs):

| Feature | Table | Key | Real-time |
|---------|-------|-----|-----------|
| Votes | `slot_selections` | (trip_id, member_name, slot_id) | ✅ |
| Write-ins | `trip_custom_options` | (trip_id, id) | ✅ |
| Bookings | `trip_booked_slots` | (trip_id, slot_id) | ✅ |
| Moments | `trip_moments` | (trip_id, member_name) | ✅ |

All tables use public RLS policies so anyone with the invite link can participate without authentication.

## Real-time Sync

Supabase Realtime subscriptions on all four tables:
- `subscribeToSelections` — listens to `slot_selections` changes
- `subscribeToTripExtras` — listens to `trip_custom_options`, `trip_moments`, and `trip_booked_slots`

When any user makes a change, all connected clients refresh automatically.
