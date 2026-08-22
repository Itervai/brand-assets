# itervai brand-assets

Canonical, public-URL-addressable subset of itervai brand assets.

**Brand SoT version:** v6.7.1
**Last sync:** 2026-05-10
**Source of truth:** [`Itervai/brand-system`](https://github.com/Itervai/brand-system) *(private)*

> ⚠️ **Do not modify files here.** This repo mirrors the approved subset of the canonical SoT. All edits flow from the private `brand-system` repo and are synced via PR.

---

## What's here (88 files)

| Folder | Contents | Count |
|---|---|---|
| `logos/PNG/` | Emblem, horizontal, vertical, wordmark — 4 color variants each | 16 |
| `logos/SVG/` | Same set as PNG, vector format | 16 |
| `avatars/` | Social profile avatars, 512px and 1024px | 8 |
| `favicons/` | Standard sizes (16, 32, 48, 180, 192, 512), both color combos | 12 |
| `documents/letterhead/` | Letterhead variants (minimal + icon-with-wordmark) | 2 |
| `documents/presentation-accents/` | Slide covers + dividers | 8 |
| `documents/report-accents/` | Watermarks + accent bar | 3 |
| `social/facebook-covers/` | FB cover (dark + white) | 2 |
| `social/instagram/posts/` | IG brand cards (dark, teal, white) | 3 |
| `social/instagram/grid/` | IG grid tiles — emblem and wordmark only | 4 |
| `social/linkedin-banners/standard/` | LinkedIn banners with V + wordmark | 3 |
| `social/linkedin-banners/themed/` | Themed banners (brand-only + icon-only) | 2 |
| `social/x-headers/` | X (Twitter) headers | 2 |

---

## URL pattern

```
https://raw.githubusercontent.com/Itervai/brand-assets/main/<path>
```

**Examples:**
- V emblem (primary teal): `https://raw.githubusercontent.com/Itervai/brand-assets/main/logos/PNG/emblem/primary-emblem@4x.png`
- Wordmark (primary teal): `https://raw.githubusercontent.com/Itervai/brand-assets/main/logos/PNG/wordmark/primary-wordmark@4x.png`
- Horizontal lockup: `https://raw.githubusercontent.com/Itervai/brand-assets/main/logos/PNG/horizontal/primary-horizontal-lockup@4x.png`
- Avatar (teal V on white): `https://raw.githubusercontent.com/Itervai/brand-assets/main/avatars/avatar_512_icon_teal_white.jpg`

---

## Locked brand facts

- **Brand name:** `itervai` (lowercase customer-facing)
- **Legal entity:** Itervai, Inc. (Delaware C Corporation)
- **Domain:** itervai.com
- **Logo:** Interwoven V — flat solid only, **NOT a lambda or arch or Fibonacci arc**
- **CTA color tokens (LOCKED):**
  - `--cta-default: #1EAC86` (teal-500)
  - `--cta-hover: #3F9C89` (teal-600)
  - `--cta-active: #488D83` (teal-700, under review)
  - `--cta-bg: #231F20` (neutral-900)
  - `--cta-text: #FFFFFF`

Always use CSS variables — **never hardcode hex** in product or design code.

---

## What's NOT here (and why)

The following files exist in the private `brand-system` repo but were intentionally excluded from this public mirror:

| File | Reason |
|---|---|
| `logos/source/logos.ai` | Source IP — kept private |
| `og-images/og-image.png` | Wordmark glyph drift (accent above 'e'); awaiting regeneration |
| `social/linkedin-banners/themed/2_iter_vai_done.jpg` | Etymology Open Decision #1 — not approved |
| `social/linkedin-banners/themed/3_build_ship_scale.jpg` | Tagline Open Decision #2 — not approved |
| `social/linkedin-banners/themed/4_process_product.jpg` | Tagline Open Decision #2 — not approved |
| `social/instagram/grid/ig_03.jpg` | Tagline Open Decision #2 — not approved |
| `social/instagram/grid/ig_05.jpg` | Tagline Open Decision #2 — not approved |
| `social/instagram/grid/ig_06.jpg` | Etymology Open Decision #1 — not approved |
| `social/instagram/grid/ig_08.jpg` | Rejected gradient V emblem (v6.5 rejection — flat solid V only) |
| `social/instagram/grid/ig_09.jpg` | Unapproved descriptor text |
| `social/instagram/grid/GRID_PREVIEW.jpg` | Composite of excluded tiles |
| `bundles/*.zip` | Redundant with individual files |

---

## Maintenance

Updates flow one direction: **private `brand-system` repo → public `brand-assets` repo**. Never edit here directly.

1. Make changes in `Itervai/brand-system` (PR-first per `itervai-git` plugin)
2. Re-run audit on changed files (verify no wordmark drift, no unapproved messaging)
3. Open PR on this repo to sync the approved subset
4. Merge after review

---

## License

All Rights Reserved. itervai brand assets are proprietary. Public visibility ≠ permission to use, modify, distribute, or repurpose. See [LICENSE](./LICENSE).

For permission requests: `legal@itervai.com`
