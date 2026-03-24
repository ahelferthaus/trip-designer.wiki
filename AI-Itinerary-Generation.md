# AI Itinerary Generation

## Overview

Itinerary generation lives in `src/lib/generateItinerary.ts`. It takes an `IntakeFormData` object, constructs a structured GPT-4o prompt, and parses the JSON response into a typed `GeneratedItinerary`.

## Model

**GPT-4o** with `response_format: { type: "json_object" }` — forces valid JSON output, no markdown wrapping, no prose. Temperature `0.8` — enough creativity for varied activity suggestions without hallucinating locations.

## Prompt Design

### System prompt
```
You are a world-class travel planner. Return ONLY valid JSON — no markdown, no explanation.
```

Short and unambiguous. The JSON-only instruction is belt-and-suspenders alongside `response_format`.

### User prompt structure
The intake data is translated into natural language context:
```
Plan a {N}-day trip to {destination}.

Group: {count} people ({adult/child breakdown})
Budget: {budget_level}
Vibe: {vibes joined by comma}
Dates: {start_date} to {end_date}
Must include: {must_haves}   ← omitted if empty
Avoid: {avoid}               ← omitted if empty
```

Followed by the full JSON schema the model must conform to.

### Output Schema
```json
{
  "title": "short trip title e.g. Florence Weekend",
  "days": [
    {
      "id": "day-1",
      "trip_id": "trip-1",
      "date": "YYYY-MM-DD",
      "day_number": 1,
      "title": "optional day title",
      "slots": [
        {
          "id": "slot-1-1",
          "day_id": "day-1",
          "slot_type": "morning",
          "status": "open",
          "options": [
            {
              "id": "opt-1-1-1",
              "slot_id": "slot-1-1",
              "title": "Activity name",
              "description": "2-3 sentence description",
              "category": "attraction",
              "estimated_cost_per_person": 20,
              "duration_minutes": 90,
              "location": { "name": "Place name", "address": "Address" },
              "photo_url": "",
              "booking_url": "",
              "weather_sensitivity": "indoor",
              "ai_generated": true
            }
          ]
        }
      ]
    }
  ]
}
```

### Prompt Rules (injected as constraints)
- 3 slots per day: morning, afternoon, evening
- 2 options per slot
- `category` must be one of: food, attraction, adventure, rest, transport
- `weather_sensitivity` must be one of: indoor, outdoor, either
- `slot_type` must be one of: morning, afternoon, evening, flex
- `estimated_cost_per_person` in USD
- Descriptions vivid and specific to destination
- Vary activity types — don't stack all attractions

## Response Parsing

```typescript
const raw = response.choices[0].message.content ?? "{}";
return JSON.parse(raw) as GeneratedItinerary;
```

Since `response_format: json_object` is set, `JSON.parse` should always succeed. The result is cast to `GeneratedItinerary` — a typed intersection of `TripDay` with nested slots and options.

## Error Handling

Errors are caught in `IntakePage.handleSubmit`:
```typescript
try {
  const result = await generateItinerary(form);
  itineraryStore.setItinerary(result);
} catch {
  itineraryStore.setError("Couldn't generate your itinerary. Please try again.");
} finally {
  itineraryStore.setLoading(false);
}
```

The `ItineraryPage` renders an error state with a "Try again" button that navigates back to `/intake`.

## Cost Estimate

The running cost total on the itinerary page sums `estimated_cost_per_person` across all *selected* options (defaulting to the first option per slot):

```typescript
for (const day of itinerary.days) {
  for (const slot of day.slots) {
    const chosenId = selected[slot.id];
    const opt = slot.options.find(o => o.id === chosenId) ?? slot.options[0];
    if (opt?.estimated_cost_per_person) total += opt.estimated_cost_per_person;
  }
}
```

This gives a live per-person estimate that updates as the user swaps options.

## Phase 2 Enhancements

- **Photo enrichment:** After generation, fetch real photos from Unsplash or Google Places API using `location.name` and populate `photo_url`
- **Booking links:** Construct Viator, OpenTable, and Google Maps URLs from location data
- **AI refinement:** Second GPT-4o call with the existing itinerary + a natural language instruction ("make Day 2 more relaxed") — returns a patched itinerary
- **Streaming:** Use OpenAI streaming to show days as they're generated rather than waiting for the full response
