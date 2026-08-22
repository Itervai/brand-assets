# assets/favicons/

Favicon set for the itervai website and any web property requiring a small brand mark. 12 files — 6 sizes × 2 color treatments.

## Sizes

| Size | Use |
|---|---|
| 16 px | Browser tab favicon (standard) |
| 32 px | High-DPI browser tab |
| 48 px | Windows pinned-tile, IE legacy |
| 180 px | Apple touch icon (iOS home-screen) |
| 192 px | Android Chrome (PWA / home-screen) |
| 512 px | PWA manifest, large web-app contexts |

## Color treatments

Each size comes in two variants:

- `teal_white` — teal V on white background. **Default for light browser chrome.**
- `white_teal` — white V on solid teal background. Stands out on dark browser chrome.

## File naming

`favicon_[size]_[variant].png`

Example: `favicon_180_teal_white.png` (180 px Apple touch icon, teal V on white).

## Provenance

Generated April 13, 2026 (PIL-based). Source previously in `~/Documents/Itervai/09-MARKETING-ASSETS/generated-asset-packs/itervai_final_assets_unzipped/02_icons/favicon/`. Now canonicalized here.

## Web-server use

A typical favicon set in HTML `<head>`:

```html
<link rel="icon" type="image/png" sizes="32x32" href="/favicons/favicon_32_teal_white.png">
<link rel="icon" type="image/png" sizes="16x16" href="/favicons/favicon_16_teal_white.png">
<link rel="apple-touch-icon" sizes="180x180" href="/favicons/favicon_180_teal_white.png">
<link rel="manifest" href="/site.webmanifest">
```

Pick whichever color treatment looks best on your target browser chrome.

## Audit status

These assets predate the v6.5 SoT (April 13). They use the **flat solid V** so they don't conflict with the v6.5 "no 3D/gradient" rule. No audit issues found.
