# TripDesigner

**TripDesigner** is an AI-powered, collaborative trip planning web app built as a mobile-first Progressive Web App (PWA).

You describe your trip — destination, dates, group, budget, vibe — and the app generates a complete day-by-day itinerary using GPT-4o. Each day has morning, afternoon, and evening slots with 2 options each. You pick the ones you want. Your whole group can join, vote on activities, and split itineraries for days when people are doing different things.

---

## What's New (March 2026)

🗺️ **Interactive Map** — Leaflet-powered map with numbered markers and route polyline connecting all your stops

🏨 **Lodging & Flights** — Deep links to Airbnb, VRBO, Hotels.com, Expedia, and Google Flights with your dates pre-filled

🧠 **AI Refinement** — Edit your itinerary with natural language: "make Day 2 more relaxed"

🎨 **10 Themes** — Choose your adventure color from Wes Anderson film palettes

☁️ **Real-Time Collaboration** — Share via invite link, vote together, see live updates

---

## Wiki Pages

| Page | What it covers |
|------|---------------|
| [Project Overview](Project-Overview) | Vision, goals, differentiator, roadmap |
| [Architecture](Architecture) | Tech stack, folder structure, data flow, maps, multi-LLM |
| [Data Model](Data-Model) | Full TypeScript types and entity relationships |
| [Intake Flow](Intake-Flow) | The 6-step wizard — how it works and why |
| [AI Itinerary Generation](AI-Itinerary-Generation) | GPT-4o prompt design, JSON schema, multi-LLM fallback |
| [Theme System](Theme-System) | Wes Anderson color palettes, CSS variables, persistence |
| [PWA & Mobile](PWA-and-Mobile) | Viewport, safe areas, home screen install |
| [Environment & Setup](Environment-and-Setup) | Local dev setup, env vars, Supabase config |
| [Roadmap](Roadmap) | Phase 1–4 build plan with current status |

---

## Quick Start

```bash
git clone https://github.com/ahelferthaus/trip-designer.git
cd trip-designer
npm install
cp .env.example .env
# Fill in your keys in .env (at least one LLM provider)
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) — resize to ~390px wide for iPhone viewport.

---

## Try It Online

Deploy to Vercel in 2 minutes:

1. Fork this repo
2. Import to [vercel.com](https://vercel.com)
3. Add your API keys as environment variables
4. Deploy

See [Environment & Setup](Environment-and-Setup) for full details.

---

## Features at a Glance

| Feature | Status |
|---------|--------|
| AI itinerary generation | ✅ |
| Multi-LLM fallback (GPT-4o/Claude/Gemini) | ✅ |
| 10 color themes | ✅ |
| Interactive map with route | ✅ |
| Lodging & flights links | ✅ |
| Activity booking links | ✅ |
| AI refinement | ✅ |
| Hidden gems per day | ✅ |
| Per-user selections | ✅ |
| Real-time collaboration | ✅ |
| Invite links | ✅ |
| iOS-native design | ✅ |
| PWA-ready | ✅ |
