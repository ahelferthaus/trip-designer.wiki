# PWA & Mobile

## Goal

TripDesigner is designed to look and feel like a native iOS app when used on iPhone — either in Safari or installed to the home screen. It is not a React Native app, but it uses every available web API to close the gap.

## Viewport Configuration

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
```

`viewport-fit=cover` is the critical flag. It tells the browser to extend the app's rendering surface all the way to the screen edges — including behind the Dynamic Island, the notch, and the home indicator bar. Without this, you get white bars at the top and bottom.

## Safe Area Insets

To prevent content from being hidden behind hardware notches and the home indicator, CSS environment variables are used:

```css
.safe-top    { padding-top: env(safe-area-inset-top); }
.safe-bottom { padding-bottom: env(safe-area-inset-bottom); }
```

These classes are applied to:
- Navigation bars (`.safe-top`) — so titles don't hide behind the Dynamic Island
- Bottom CTAs (`.safe-bottom`) — so buttons clear the home indicator

On devices without notches (older iPhones, iPads, desktop), `env(safe-area-inset-*)` returns `0` — no extra padding.

## Home Screen Install (PWA)

When added to the iPhone home screen via Safari → Share → Add to Home Screen:

```html
<meta name="apple-mobile-web-app-capable" content="yes" />
<meta name="apple-mobile-web-app-status-bar-style" content="default" />
<meta name="apple-mobile-web-app-title" content="TripDesigner" />
```

- `apple-mobile-web-app-capable` — hides the Safari browser chrome (URL bar, toolbar). App runs full-screen.
- `apple-mobile-web-app-status-bar-style: default` — light status bar icons on dark backgrounds. Options: `default`, `black`, `black-translucent`.
- `apple-mobile-web-app-title` — the label under the home screen icon.

## Theme Color

```html
<meta name="theme-color" content="#007AFF" />
```

Sets the browser/status bar color on Android and some iOS contexts. Matches the default iOS blue accent.

## Touch Behavior

```css
* {
  -webkit-tap-highlight-color: transparent;
}
```

Removes the grey tap flash on tappable elements — a tell-tale sign of a "web app" vs a native app.

```css
html, body {
  overscroll-behavior: none;
}
```

Disables the rubber-band bounce past the top/bottom of the page. On iOS, this prevents the "pull to reveal URL bar" behavior that makes web apps feel non-native.

## Font Stack

```css
font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "SF Pro Text", "Helvetica Neue", sans-serif;
```

`-apple-system` resolves to SF Pro on iOS/macOS — Apple's system font. This is the same font used in Settings, Messages, and every native app. On Android and Windows, it falls back to the system sans-serif. No font is downloaded.

## Interactive States

All tappable elements use `active:opacity-70` (Tailwind) or `active:scale-[0.98]` — subtle feedback on press, matching iOS interaction patterns.

## Recommended Dev Viewport

When developing in Chrome, open DevTools → device toolbar and set to **iPhone 15 Pro** (393 × 852px). This gives an accurate preview including safe areas if you enable them in the device toolbar settings.

## Phase 2: Full PWA Manifest

For a proper installable PWA with a custom icon and splash screen, add:

```json
// public/manifest.json
{
  "name": "TripDesigner",
  "short_name": "TripDesigner",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#F2F2F7",
  "theme_color": "#007AFF",
  "icons": [
    { "src": "/icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/icon-512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

And link it in `index.html`:
```html
<link rel="manifest" href="/manifest.json" />
```
