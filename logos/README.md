# assets/logos/

The 16 official itervai logo variants — **the locked logo system**. Delivered by the external brand designer May 9, 2026. Adopted in SoT v6.3 §8.

## Structure

| Folder | Format | Use |
|---|---|---|
| `svg/` | Vector masters (16 files) | Default for web, print, anywhere scalable. |
| `png/` | Raster @4x (16 files) | When SVG isn't supported (some legacy tools, fast image previews). |
| `source/` | `logos.ai` | Adobe Illustrator master. Edit only if commissioning a new variant. |

## The 16 variants

4 lockups × 4 treatments:

| | primary | dark-primary | white | black |
|---|---|---|---|---|
| **horizontal** | teal on white (default) | teal on dark | white reversed | monochrome |
| **vertical** | stacked, narrow placements | stacked on dark | stacked white reversed | stacked monochrome |
| **wordmark-only** | teal text | teal text on dark | white text reversed | monochrome text |
| **emblem-only** | V mark, teal | V mark, teal on dark | V mark, white reversed | V mark, monochrome |

## Naming convention

`[treatment]-[lockup-name][@scale].[ext]`

Examples:
- `primary-horizontal-lockup@4x.png`
- `white-emblem.svg`
- `dark-primary-vertical-lockup.svg`
- `black-wordmark@4x.png`

(For emblem-only files, the legacy designer naming is `emblem-[treatment].svg` — `emblem-primary.svg`, `emblem-white.svg`, etc. Both naming conventions appear in the SVG folder.)

## Hard rules — what to never do with the logo

- **No 3D / gradient / dimensional / shaded V renderings.** Only the flat solid V is canonical (SoT v6.5).
- No two-tone wordmark (`iter` one color, `ai` another).
- No rotation, skew, distortion.
- No unauthorized shadows, glows, or outlines.
- No recoloring outside the approved palette.
- No placement on busy imagery or low-contrast backgrounds.

Full misuse rules in SoT §8.8.

## Background rules

- **Preferred:** white (`#FFFFFF`) or warm neutral-50 (`#F7F7F6`).
- **Reversed white** is the only correct treatment on dark / saturated backgrounds.
- Avoid placement on photos or noisy textures.

## Minimum sizes (working defaults)

| Variant | Min width |
|---|---|
| Horizontal lockup | 120 px |
| Vertical lockup | 96 px |
| Wordmark-only | 90 px |
| Emblem-only | 32 px |

Below these, the wordmark counters lose definition.

## Source files

`source/logos.ai` is the Adobe Illustrator master. Touching it requires Illustrator + brand approval. SVG / PNG exports are derived from it.
