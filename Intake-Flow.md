# Intake Flow

The intake wizard lives at `/intake` (`src/pages/IntakePage.tsx`). It's a 6-step linear flow that collects everything needed to generate an itinerary.

## Steps

### Step 1 — Where to?
**Field:** Free text destination  
**Validation:** Non-empty string  
**Why free text:** No Google Places API key needed for Phase 1. The destination name is passed directly to GPT-4o which knows geography well enough to generate location-specific activities. Google Places autocomplete is a Phase 2 addition.

### Step 2 — When?
**Fields:** Start date, end date  
**Validation:** Both set, end after start  
**Output:** `start_date`, `end_date` (ISO strings), plus a computed "X-day trip" confirmation  
**Note:** Day count is computed as `Math.round((end - start) / 86400000)` and passed to GPT-4o to calibrate how many days to generate.

### Step 3 — Who's coming?
**Fields:** List of group members — name, type (adult/child), age (if child)  
**Validation:** At least 1 member  
**Why it matters:** Group composition is injected into the AI prompt as natural language — `"2 adults, child age 8, child age 13"`. This meaningfully affects what activities are suggested (skip the wine bars if there are young kids).  
**Interaction:** Add/remove rows, type selector per person, age field appears conditionally for children.

### Step 4 — Budget
**Fields:** Single selection — Budget 🎒 / Mid-range ✈️ / Splurge 🥂  
**Validation:** One selected  
**Design:** Full-width tappable rows (iOS-style). No number field by default — the level is sufficient for AI calibration. Optional explicit amount can be stored but isn't surfaced in Phase 1 UI.

### Step 5 — Vibe
**Fields:** Multi-select chips, max 3  
**Options:** Relaxed 🏖️ / Adventure 🧗 / Culture 🏛️ / Food & Drink 🍷 / Nightlife 🎵 / Nature 🏔️ / Family-friendly 👨‍👩‍👧 / Romance 💑  
**Validation:** At least 1 selected  
**Why max 3:** Prevents conflicting signals to the AI. A "Relaxed + Adventure + Nightlife" trip is incoherent. 3 is enough specificity without contradiction.

### Step 6 — Anything else? (Optional)
**Fields:** Must-haves textarea, Avoid textarea  
**Validation:** None — fully optional  
**Examples:**
- Must-haves: "Must do the Uffizi. Need a beach day."
- Avoid: "No overly touristy spots. No spicy food."  
These are passed verbatim to GPT-4o as hard constraints.

## State Management

Form state lives in `TripStoreContext` (`src/store/tripStore.ts`). Each step has a dedicated setter:
- `setDestination(location)`
- `setDates(start, end)`
- `setGroupMembers(members[])`
- `setBudget(level, amount?)`
- `setVibes(vibes[])`
- `setNotes(must_haves, avoid)`

Local component state (`useState`) handles the group members list during editing — only committed to the store on "Continue" or final submit.

## Submit Flow

On "Build my trip 🚀":
1. `store.setGroupMembers(members)` — flush local state to store
2. `itineraryStore.setLoading(true)`
3. `navigate("/itinerary")` — immediate redirect (user sees spinner)
4. `generateItinerary(form)` — async GPT-4o call in background
5. On success: `itineraryStore.setItinerary(result)` → page re-renders with data
6. On failure: `itineraryStore.setError(message)` → error state with retry

The navigate-first pattern means there's no blocking wait on the intake screen. The user sees the itinerary page loading rather than a frozen "Build my trip" button.

## Navigation

- Back button returns to previous step (or Home from step 1)
- Progress bar fills proportionally with each step
- Continue button disabled until step validation passes
- Keyboard: Enter key advances on text input steps
