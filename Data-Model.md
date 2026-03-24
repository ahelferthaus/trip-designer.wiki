# Data Model

All types live in `src/lib/types.ts`.

## Entity Hierarchy

```
Trip
 └── TripDay (one per calendar day)
      └── ActivitySlot (morning / afternoon / evening / flex)
           └── ActivityOption (2 per slot — user picks one)
                └── Vote (Phase 3 — collab voting)

Trip
 └── TripMember (owner + collaborators)
 └── Attendance (per member per day — going / not going)
```

## Core Types

### Trip
```typescript
interface Trip {
  id: string;
  title: string;
  destination: Location;
  start_date: string;         // ISO date "YYYY-MM-DD"
  end_date: string;
  created_by: string;
  invite_code?: string;       // Phase 3 — share link token
  budget_level: BudgetLevel;  // "budget" | "mid" | "splurge"
  budget_amount?: number;     // Optional explicit number
  vibes: TripVibe[];          // Up to 3 tags
  group_size: number;
  group_description?: string; // e.g. "2 adults, 2 kids ages 8 and 13"
  must_haves?: string;
  avoid?: string;
  status: TripStatus;         // "planning" | "active" | "completed"
  created_at: string;
}
```

### TripDay
```typescript
interface TripDay {
  id: string;
  trip_id: string;
  date: string;
  day_number: number;
  title?: string;   // Optional label e.g. "Beach Day"
  notes?: string;
}
```

### ActivitySlot
```typescript
interface ActivitySlot {
  id: string;
  day_id: string;
  slot_type: SlotType;              // "morning" | "afternoon" | "evening" | "flex"
  start_time?: string;
  end_time?: string;
  selected_option_id?: string;      // The winner (after vote or manual pick)
  status: SlotStatus;               // "open" | "decided"
}
```

### ActivityOption
The most data-rich entity — one AI-generated option per slot.
```typescript
interface ActivityOption {
  id: string;
  slot_id: string;
  title: string;
  description: string;
  category: ActivityCategory;             // "food" | "attraction" | "adventure" | "rest" | "transport"
  estimated_cost_per_person?: number;     // USD
  duration_minutes?: number;
  location?: Location;
  photo_url?: string;                     // Phase 2 — Unsplash/Pexels/Google Places
  booking_url?: string;                   // Phase 2 — Viator, OpenTable, etc.
  weather_sensitivity: WeatherSensitivity; // "indoor" | "outdoor" | "either"
  ai_generated: boolean;
}
```

### Vote (Phase 3)
```typescript
interface Vote {
  id: string;
  option_id: string;
  user_id: string;
  value: "up" | "down";
  created_at: string;
}
```

### Attendance (Phase 3)
```typescript
interface Attendance {
  id: string;
  day_id: string;
  user_id: string;
  attending: boolean;
  note?: string;
}
```

### TripMember (Phase 3)
```typescript
interface TripMember {
  id: string;
  trip_id: string;
  user_id?: string;       // Nullable pre-signup (invite by name)
  display_name: string;
  role: MemberRole;       // "owner" | "collaborator"
}
```

## Intake Form State

The intake wizard builds an `IntakeFormData` object before any Trip is persisted:
```typescript
interface IntakeFormData {
  destination: Location | null;
  start_date: string;
  end_date: string;
  group_members: GroupMember[];   // [{ name, type: "adult"|"child", age? }]
  budget_level: BudgetLevel | null;
  budget_amount?: number;
  vibes: TripVibe[];
  must_haves?: string;
  avoid?: string;
}
```

## Enum Types

```typescript
type BudgetLevel         = "budget" | "mid" | "splurge"
type TripVibe            = "relaxed" | "adventure" | "culture" | "food" | "nightlife" | "nature" | "family" | "romance"
type SlotType            = "morning" | "afternoon" | "evening" | "flex"
type ActivityCategory    = "food" | "attraction" | "adventure" | "rest" | "transport"
type WeatherSensitivity  = "indoor" | "outdoor" | "either"
type SlotStatus          = "open" | "decided"
type TripStatus          = "planning" | "active" | "completed"
type MemberRole          = "owner" | "collaborator"
```

## Location

Shared sub-type used by Trip (destination) and ActivityOption:
```typescript
interface Location {
  name: string;
  address?: string;
  lat?: number;
  lng?: number;
  google_place_id?: string;   // Phase 2 — Google Places integration
}
```
