# assets/og-images/

Open Graph and social-share images. These appear when someone shares an itervai URL on LinkedIn, X, Slack, iMessage, WhatsApp, etc.

## Files

| File | Dimensions | Use |
|---|---|---|
| `og-image.png` | 1200 × 630 px | Default site-wide OG image. Currently deployed at `https://www.itervai.com/og-image.png`. |

## Specs

- **Standard OG image:** 1200 × 630 (Facebook / LinkedIn / Slack)
- **X large card:** 1200 × 628 (close enough that 1200 × 630 works)
- **WhatsApp / iMessage preview:** 1200 × 630 generally renders fine

If you need smaller variants for specific platforms, generate from this base.

## Brand requirements

OG images must follow the standard v6.5 brand rules:

- Flat solid V (no 3D, no gradient).
- itervai wordmark visible (single color, lowercase).
- No "consulting" framing in any overlay text.
- No revenue brackets in audience-targeting overlays.
- No founder names in the image.
- Optional tagline / hero — if shown, must align with the locked website hero ("One person runs the whole show.") or use a v6.5-approved variant.

## Live deployment

The current `og-image.png` here is byte-identical to the file deployed at `~/Code/apps/Website-itervai/public/og-image.png`. Keep them in sync — when the canonical OG image changes, update both.

## Future variants

- LinkedIn-specific (1200 × 627)
- X card-specific (1200 × 675)
- Reels / story (1080 × 1920)

When these are added, name them `og-image-[platform].png`.
