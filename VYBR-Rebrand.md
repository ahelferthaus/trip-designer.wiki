# VYBR Rebrand

## What Changes
- App name: VYBR → **VYBR**
- All UI text, page titles, meta tags, PWA manifest
- GitHub repo description
- Vercel project name / custom domain
- package.json name field
- index.html title + meta tags
- HomePage.tsx branding text
- README.md header and references
- Any hardcoded "VYBR" strings

## What Stays the Same
- All functionality unchanged
- Database schema unchanged (no "VYBR" in DB)
- File/folder structure unchanged
- Git history preserved
- Supabase project unchanged

## Files to Update

| File | Change |
|------|--------|
| `package.json` | `"name": "vybr"` |
| `index.html` | `<title>VYBR</title>`, meta description, OG tags |
| `src/pages/HomePage.tsx` | "Welcome to" → "Welcome to", "VYBR" → "VYBR" |
| `src/lib/generateItinerary.ts` | System prompt if it mentions app name |
| `README.md` | All references |
| `CLAUDE_TASK.md` | Header references |
| PWA manifest (if exists) | `"name": "VYBR"`, `"short_name": "VYBR"` |

## Domain Strategy
- Primary: `vybr.com` or `vybr.app`
- Vercel: custom domain on existing project
- Old URLs redirect to new domain (Vercel handles this)

## Trademark
- VYBR is a registered trademark
- VYBR capitalizes on the VYBR brand identity
- The name signals: trip + vibe/energy
