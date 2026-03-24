# Project Overview

## What It Is

TripDesigner is a collaborative AI trip planning app. You enter the details of a trip and it generates a complete, structured itinerary — day by day, slot by slot — with real activity options, cost estimates, and booking links. Multiple people can join a shared trip room, vote on what to do, and mark which days they're attending.

## The Problem It Solves

Planning a group trip is painful. You're juggling:
- Conflicting preferences
- Different budgets
- Days when not everyone is there
- Someone always ends up doing all the work

Existing tools don't help. TripIt is a calendar. Google Trips is dead. ChatGPT gives you a wall of text.

TripDesigner is built around the insight that the hard part isn't *finding* things to do — it's *deciding together*. The collaborative itinerary design layer is what makes this different.

## Core Differentiator

**Collaborative real-time itinerary design.** Not just AI-generated suggestions. An actual shared planning surface where your group picks, votes, and adapts the trip together.

## Key Features

### Phase 1 (Built)
- 6-step intake wizard: destination, dates, group, budget, vibe, notes
- GPT-4o itinerary generation — structured JSON, day → slot → option hierarchy
- Activity selection: tap to pick your preferred option per slot
- Running cost estimate per person
- Wes Anderson color theme switcher (10 palettes, localStorage persistent)
- iOS-native look and feel: SF Pro font, iOS blue, grouped lists, safe area insets
- PWA-ready: add to home screen, full-screen, no browser chrome

### Phase 2 (Next)
- Real photos via Unsplash/Pexels/Google Places
- Live booking links (Google Maps, Viator, OpenTable)
- Weather context per day
- AI refinement: natural language — "make Day 2 more relaxed"

### Phase 3 (Collab Layer)
- Supabase auth + real-time sync
- Invite friends via link
- Shared itinerary view
- Vote on activity options (thumbs up/down)
- Going / not going per day

### Phase 4 (Advanced)
- Split itineraries: different activities for different people on the same day
- Conflict detection: closures, bad weather, logistic issues
- Post-trip memory book: auto-generated shareable photo timeline

## Design Principles

1. **Mobile-first** — built for iPhone, works everywhere
2. **AI does the heavy lifting** — user inputs intent, AI handles complexity
3. **Opinionated defaults** — 3 slots/day, 2 options/slot. Tight, not overwhelming
4. **Collab is core** — not bolted on later, designed in from the start
5. **iOS native feel** — not a web app that feels like a web app
