# TripDesigner

**TripDesigner** is an AI-powered, collaborative trip planning web app built as a mobile-first Progressive Web App (PWA).

You describe your trip — destination, dates, group, budget, vibe — and the app generates a complete day-by-day itinerary using GPT-4o. Each day has morning, afternoon, and evening slots with 2 options each. You pick the ones you want. In future phases, your whole group can join, vote on activities, and split itineraries for days when people are doing different things.

---

## Wiki Pages

| Page | What it covers |
|------|---------------|
| [Project Overview](Project-Overview) | Vision, goals, differentiator, roadmap |
| [Architecture](Architecture) | Tech stack, folder structure, data flow |
| [Data Model](Data-Model) | Full TypeScript types and entity relationships |
| [Intake Flow](Intake-Flow) | The 6-step wizard — how it works and why |
| [AI Itinerary Generation](AI-Itinerary-Generation) | GPT-4o prompt design, JSON schema, error handling |
| [Theme System](Theme-System) | Wes Anderson color palettes, CSS variables, persistence |
| [PWA & Mobile](PWA-and-Mobile) | Viewport, safe areas, home screen install |
| [Environment & Setup](Environment-and-Setup) | Local dev setup, env vars, Supabase config |
| [Roadmap](Roadmap) | Phase 1–4 build plan |

---

## Quick Start

```bash
git clone https://github.com/ahelferthaus/trip-designer.git
cd trip-designer
npm install
cp .env.example .env
# Fill in your keys in .env
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) — resize to ~390px wide for iPhone viewport.
