# TripVYBR Rebrand

## What Changes
- App name: TripDesigner → **TripVYBR**
- All UI text, page titles, meta tags, PWA manifest
- GitHub repo description
- Vercel project name / custom domain
- package.json name field
- index.html title + meta tags
- HomePage.tsx branding text
- README.md header and references
- Any hardcoded "TripDesigner" strings

## What Stays the Same
- All functionality unchanged
- Database schema unchanged (no "TripDesigner" in DB)
- File/folder structure unchanged
- Git history preserved
- Supabase project unchanged

## Files to Update

| File | Change |
|------|--------|
| `package.json` | `"name": "tripvybr"` |
| `index.html` | `<title>TripVYBR</title>`, meta description, OG tags |
| `src/pages/HomePage.tsx` | "Welcome to" → "Welcome to", "TripDesigner" → "TripVYBR" |
| `src/lib/generateItinerary.ts` | System prompt if it mentions app name |
| `README.md` | All references |
| `CLAUDE_TASK.md` | Header references |
| PWA manifest (if exists) | `"name": "TripVYBR"`, `"short_name": "TripVYBR"` |

## Domain Strategy
- Primary: `tripvybr.com` or `tripvybr.app`
- Vercel: custom domain on existing project
- Old URLs redirect to new domain (Vercel handles this)

## Trademark
- VYBR is a registered trademark
- TripVYBR capitalizes on the VYBR brand identity
- The name signals: trip + vibe/energy
