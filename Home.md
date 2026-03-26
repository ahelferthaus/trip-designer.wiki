# VYBR

**VYBR** is an AI-powered, collaborative trip planning web app built as a mobile-first Progressive Web App (PWA).

You describe your trip — destination, dates, group, budget, vibe — and the app generates a complete day-by-day itinerary using GPT-4o. Each day has morning, afternoon, and evening slots with 2-3 options each. Your group joins via link, votes on favorites, writes in their own suggestions, books confirmed plans, and shares memorable moments — all synced in real-time.

---

## What's New (March 2026)

👤 **User Profiles** — Sign up for persistent trips across devices. Initials or emoji avatars.

☁️ **Persistent Trips** — Trips tied to your account. Sign out, switch devices, trips are still there.

👥 **Travel Partner Presets** — Save frequent companions + named groups. Load into intake with one tap.

📧 **Email Invitations** — Invite by email with token-based auto-accept.

✍️ **Write-in Options** — Add your own activity or restaurant to any slot. Persisted + shared with all members.

✅ **Booking** — Mark options as "Booked". Only booked items show on the Full Trip view.

⭐ **Most Memorable Moment** — Each person shares their trip highlight. Visible to all.

🗺️ **Google Maps** — Replaced Leaflet with instant Google Maps embed + per-activity links.

🎨 **10 Themes** — Wes Anderson film palettes.

---

## Wiki Pages

| Page | What it covers |
|------|---------------|
| [Project Overview](Project-Overview) | Vision, goals, differentiator |
| [Architecture](Architecture) | Tech stack, folder structure, data flow |
| [Data Model](Data-Model) | Full database schema + TypeScript types |
| [Intake Flow](Intake-Flow) | The 7-step wizard |
| [AI Itinerary Generation](AI-Itinerary-Generation) | Prompt design, JSON schema, multi-LLM fallback |
| [Collaboration](Collaboration) | Voting, write-ins, booking, moments, real-time sync |
| [Theme System](Theme-System) | Wes Anderson color palettes, CSS variables |
| [PWA & Mobile](PWA-and-Mobile) | Viewport, safe areas, home screen install |
| [Environment & Setup](Environment-and-Setup) | Local dev, env vars, Supabase, Vercel deploy |
| [VYBR Rebrand](VYBR-Rebrand) | App rename plan & files to update |
| [Public Trips](Public-Trips) | Publishing, search, clone, reviews |
| [Social Network](Social-Network) | Follows, feed, comments, likes, privacy |
| [GPS Tracking](GPS-Tracking) | Recording, playback, elevation, animation |
| [Photos & HealthKit](Photos-and-HealthKit) | Per-activity photos, step tracking, fitness stats |
| [Trip Movie & Photo Book](Trip-Movie-and-Photo-Book) | Video generator, PDF photo book, print-on-demand |
| [Roadmap](Roadmap) | Phase 1–12 build plan with current status |

---

## Quick Start

```bash
git clone https://github.com/ahelferthaus/vybr.git
cd vybr
npm install
# Create .env with your keys (see Environment & Setup)
npm run dev
```

Open [http://localhost:5173](http://localhost:5173).

---

## Features at a Glance

| Feature | Status |
|---------|--------|
| AI itinerary generation (GPT-4o/Claude/Gemini) | ✅ |
| 7-step intake wizard | ✅ |
| Real-time collaborative voting | ✅ |
| Write-in custom options | ✅ |
| Book & lock options | ✅ |
| Most Memorable Moment | ✅ |
| User profiles + avatars | ✅ |
| Persistent cloud trips | ✅ |
| Travel partner presets | ✅ |
| Email invitations | ✅ |
| Google Maps integration | ✅ |
| AI refinement | ✅ |
| Hidden gems per day | ✅ |
| Lodging & flights links | ✅ |
| 10 color themes | ✅ |
| iOS-native design | ✅ |
| PWA-ready | ✅ |
