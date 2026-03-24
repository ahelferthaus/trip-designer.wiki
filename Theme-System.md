# Theme System

## Overview

TripDesigner ships with 11 color themes: a default iOS blue and 10 themes pulled from a real Wes Anderson film color database. Each theme repaints the entire app instantly via CSS custom properties.

## Wes Anderson Films

| Theme ID | Film | Year | Palette Character |
|----------|------|------|-------------------|
| `ios-default` | Default | — | Clean iOS blue |
| `grand-budapest` | The Grand Budapest Hotel | 2014 | Cotton-candy pink, regal purple, rich red |
| `moonrise-kingdom` | Moonrise Kingdom | 2012 | Golden yellows, earthy greens, soft browns |
| `royal-tenenbaums` | The Royal Tenenbaums | 2001 | Muted teal, bold reds, warm neutrals |
| `fantastic-mr-fox` | Fantastic Mr. Fox | 2009 | Rich oranges, golden yellows, rustic browns |
| `life-aquatic` | The Life Aquatic with Steve Zissou | 2004 | Aquatic blues, seafoam teals, equipment yellows |
| `darjeeling` | The Darjeeling Limited | 2007 | Saffron reds, peacock greens, marigold yellows |
| `french-dispatch` | The French Dispatch | 2021 | Newsprint blacks, paper whites, coffeehouse neutrals |
| `isle-of-dogs` | Isle of Dogs | 2018 | Muted greys, warning reds, hope yellows |
| `bottle-rocket` | Bottle Rocket | 1996 | Crimson reds, slate greens, industrial greys |

## Theme Definition

Each theme in `src/lib/themes.ts` defines 9 semantic color roles:

```typescript
interface Theme {
  id: string;
  film: string;
  year: string;
  description: string;
  colors: {
    bg: string;           // Page background
    card: string;         // Card/surface color
    accent: string;       // Primary action color (buttons, checkmarks, progress)
    accentText: string;   // Text on accent backgrounds (usually white)
    label: string;        // Primary text
    secondary: string;    // Secondary/muted text
    separator: string;    // Dividers and borders
    fill: string;         // Inactive fills (disabled states, progress track)
    navBg: string;        // Navigation bar background (often the most vivid color)
  };
  swatch: string[];       // 4 hex values shown as preview circles in the picker
}
```

## How Themes Are Applied

When a theme is selected, `ThemeStore` sets all 9 values as CSS custom properties on `document.documentElement`:

```typescript
useEffect(() => {
  const root = document.documentElement;
  root.style.setProperty("--td-bg", theme.colors.bg);
  root.style.setProperty("--td-card", theme.colors.card);
  root.style.setProperty("--td-accent", theme.colors.accent);
  // ... etc
  document.body.style.backgroundColor = theme.colors.bg;
}, [theme]);
```

Every themed component reads these variables via inline styles:
```tsx
<div style={{ backgroundColor: "var(--td-bg)", color: "var(--td-label)" }}>
```

No Tailwind color classes are used for theme-sensitive elements — this ensures instant repainting without class regeneration.

## Persistence

The selected theme ID is saved to `localStorage` under the key `td-theme`. On app load, `ThemeProvider` reads this and restores the theme before first render:

```typescript
const [theme, setThemeState] = useState<Theme>(() => {
  const saved = localStorage.getItem("td-theme");
  return themes.find(t => t.id === saved) ?? defaultTheme;
});
```

This means the theme persists across refreshes and home-screen re-opens.

## Theme Picker UI

The theme picker lives at `/theme` (`src/pages/ThemePage.tsx`). It's accessible via the 🎨 button on the home screen.

Each theme card shows:
- 4 color swatches (circles)
- Film name and year
- One-line palette description
- A checkmark on the currently active theme
- The card border highlights in the theme's own accent color when selected

## Adding a New Theme

1. Add a new `Theme` object to the `themes` array in `src/lib/themes.ts`
2. Give it a unique `id`
3. Define all 9 color roles
4. Pick 4 representative hex values for `swatch[]`

No other changes needed — the picker, store, and CSS variable system all pick it up automatically.
