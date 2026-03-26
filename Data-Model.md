# Data Model

## Database Tables

### Core Trip Tables

**`trips`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | Auto-generated |
| title | text | AI-generated trip title |
| destination | text | City/region name |
| start_date | date | |
| end_date | date | |
| invite_code | text (unique) | 8-char random code for sharing |
| passcode | text | Default "1234" |
| form_data | jsonb | Complete IntakeFormData |
| itinerary_data | jsonb | Complete GeneratedItinerary |
| created_by | text | Display name of creator |
| user_id | uuid (FK → auth.users) | Nullable for anonymous trips |
| created_at | timestamptz | |

**`trip_members`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| user_id | uuid (FK → auth.users) | Nullable |
| display_name | text | Unique per trip |
| joined_at | timestamptz | |

**`slot_selections`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| member_name | text | Who voted |
| slot_id | text | References slot in itinerary JSON |
| option_id | text | References option in itinerary JSON |
| updated_at | timestamptz | |

### Collaboration Tables

**`trip_custom_options`** — Write-in options
| Column | Type | Notes |
|--------|------|-------|
| id | text | Client-generated unique ID |
| trip_id | uuid (FK → trips) | PK with id |
| slot_id | text | Which time slot |
| title | text | Activity name |
| description | text | |
| category | text | food/attraction/adventure |
| created_by_name | text | Who added it |
| created_at | timestamptz | |

**`trip_moments`** — Most Memorable Moment
| Column | Type | Notes |
|--------|------|-------|
| trip_id | uuid (FK → trips) | PK with member_name |
| member_name | text | |
| moment | text | The highlight text |
| updated_at | timestamptz | |

**`trip_booked_slots`** — Booked/confirmed options
| Column | Type | Notes |
|--------|------|-------|
| trip_id | uuid (FK → trips) | PK with slot_id |
| slot_id | text | |
| option_id | text | Which option is booked |
| booked_by | text | Who booked it |
| booked_at | timestamptz | |

### User Tables

**`user_profiles`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK, FK → auth.users) | |
| display_name | text | |
| avatar_type | text | "initials", "emoji", or "upload" |
| avatar_value | text | Emoji char or upload URL |
| default_passcode | text | |

**`travel_partners`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| user_id | uuid (FK → auth.users) | |
| name | text | |
| type | text | "adult" or "child" |
| age | int | For children |

**`partner_groups`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| user_id | uuid (FK → auth.users) | |
| name | text | e.g. "Family" |
| partner_ids | uuid[] | References travel_partners |

**`trip_invitations`**
| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| trip_id | uuid (FK → trips) | |
| invited_by | uuid (FK → auth.users) | |
| invited_email | text | |
| status | text | "pending", "accepted", "expired" |
| token | text (unique) | 16-char random token |
| expires_at | timestamptz | Default: 7 days |

## Row Level Security

| Table | Policy |
|-------|--------|
| trips, trip_members, slot_selections | Public (anyone can read/write) |
| trip_custom_options, trip_moments, trip_booked_slots | Public (anyone can read/write) |
| user_profiles | Owner only (auth.uid() = id) |
| travel_partners, partner_groups | Owner only (auth.uid() = user_id) |
| trip_invitations | Public read, auth insert/update |

## TypeScript Interfaces

Key types in `src/lib/types.ts`:

- `IntakeFormData` — Complete form state (destination, dates, group, budget, vibes, notes)
- `GroupMember` — { name, type, age? }
- `ActivityOption` — { id, title, description, category, cost, duration, location, isCustom?, createdBy? }
- `UserProfile` — { id, display_name, avatar_type, avatar_value }
- `TravelPartner` — { id, user_id, name, type, age? }
- `PartnerGroup` — { id, user_id, name, partner_ids[] }
- `TripInvitation` — { id, trip_id, invited_by, invited_email, status, token }

## Data Flow

```
Create trip:
  IntakePage → generateItinerary(AI) → saveTrip(localStorage) → saveCloudTrip(Supabase)

Vote:
  ItineraryPage → selectOption → saveUserSelection(localStorage) + saveCloudSelection(Supabase)

Write-in:
  ItineraryPage → handleAddWriteIn → saveCustomOption(trip_custom_options table)

Book:
  ItineraryPage → handleBookSlot → saveBookedSlot(trip_booked_slots table)

Moment:
  ItineraryPage → handleSaveMoment → saveMemorableMoment(trip_moments table)

Join:
  JoinPage → getTripByInviteCode → passcode verify → joinTrip(trip_members) → load itinerary
```
