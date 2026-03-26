# Intake Flow

The intake is a 7-step wizard that collects everything the AI needs to generate a personalized itinerary.

## Steps

### Step 1: Where to?
- Free-text destination input
- Examples: "Florence, Italy", "Tokyo", "Amalfi Coast"

### Step 2: When?
- Calendar picker for start and end dates
- Shows calculated trip duration (e.g. "5-day trip")

### Step 3: Who's coming?
- Add group members with name, type (adult/child), and age (for children)
- **Group Preset Picker** (auth only): Load a saved partner group with one tap
- Members pre-filled from the selected group

### Step 4: Budget
- Three tiers: Budget / Mid-range / Splurge
- Optional dollar amount + currency (USD, EUR, GBP, JPY, CAD, AUD)
- Optional "per person" toggle

### Step 5: Vibe
- Pick up to 3 vibes: Relaxed, Adventure, Culture, Food & Drink, Nightlife, Nature, Family-friendly, Romance
- Influences activity selection and tone

### Step 6: Anything else?
- Must-haves ("Must do the Uffizi")
- Avoid ("No overly touristy spots")
- Dietary restrictions ("Vegetarian, nut allergy")
- Mobility/accessibility ("Wheelchair accessible")

### Step 7: Review
- Summary of all selections
- "Build my trip" button triggers AI generation

## Data Shape

```typescript
interface IntakeFormData {
  destination: Location | null;
  start_date: string;
  end_date: string;
  group_members: GroupMember[];
  budget_level: BudgetLevel | null;
  budget_amount?: number;
  budget_currency?: Currency;
  budget_per_person?: boolean;
  vibes: TripVibe[];
  must_haves?: string;
  avoid?: string;
  dietary?: string;
  mobility?: string;
}
```

## After Submit

1. Navigate to `/itinerary` immediately (shows loading spinner)
2. Call `generateItinerary(form)` — AI generates the full itinerary
3. Save to localStorage via `saveTrip()`
4. If Supabase configured + user authenticated: `saveCloudTrip()` with `user_id`
5. Display the itinerary
