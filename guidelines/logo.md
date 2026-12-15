# Logo

## The logo

The Copernicus Beer logo is a **circular portrait of Nicolaus Copernicus wearing a red bottle cap**, with `www.copernicusbeer.xyz` set in Source Code Pro along the bottom edge of the disc. It was designed by Bas van der Paardt and created in Adobe Illustrator on 5 May 2022.

- The portrait is a posterised greyscale engraving on a light-grey disc (`#F5F5F5`).
- The cap is a photographic red bottle cap (`#C81F21` mid-tone). It is the only colour.
- The URL is part of the artwork.

There is **no separate wordmark logo**. The word COPERNICUS on the label is a typographic element, not a logo (see [STYLE.md](../STYLE.md#typography)).

## Inventory

All files are byte-identical copies of the originals in [zineatoo/Copernicus](https://github.com/zineatoo/Copernicus) (commit `fc991d4`). Checksums are in [`assets/logos/SHA256SUMS`](../assets/logos/SHA256SUMS).

| File | Type | Size | Background | Use |
|---|---|---|---|---|
| `Copernicus Logo.pdf` | PDF (Illustrator) | 384 × 384 pt (135.6 mm) | Transparent | **Master.** Print, and the source for any export |
| `Copernicus Logo@4x.png` | PNG, alpha | 1538 × 1538 px | Transparent | Web hero, presentations, social |
| `Copernicus Logo@2x.png` | PNG, alpha | 770 × 769 px | Transparent | Web, documents |
| `Copernicus Logo.png` | PNG, alpha | 193 × 193 px | Transparent | Small UI, avatars |
| `Copernicus Logo wbg.pdf` | PDF (Illustrator) | 384 × 384 pt | White square | Print where a white square is wanted |
| `Copernicus Logo wbg@4x.png` | PNG | 1538 × 1538 px | White square | Profile pictures, platforms without transparency |
| `Copernicus Logo wbg@2x.png` | PNG | 770 × 769 px | White square | Same, smaller |
| `Copernicus Logo wbg.png` | PNG | 193 × 193 px | White square | Same, smallest |

"wbg" means **with white background**. The artwork is otherwise identical. In all files the disc fills about 91.5% of the canvas, so there's a small built-in margin.

The master PDF is also preserved, with an OpenTimestamps proof, as [`assets/timestamps/Copernicus Logo.pdf`](../assets/timestamps/) (identical file).

### Other versions seen in use (not in the original set)

| Version | Where | Status |
|---|---|---|
| Logo with a **black outer ring** on white ([`assets/examples/website-logo-ring-variant.webp`](../assets/examples/website-logo-ring-variant.webp)) | Website (from the WordPress site); collab lock-up with Devil's Share | **Unverified.** No original source file. Don't use it for new work until the designer confirms it |
| Logo in a collab lock-up: `[logo] × [partner logo]`, both in circles ([`collab-devils-share.webp`](../assets/examples/collab-devils-share.webp)) | Copernicus X Devil's Share | Established pattern for collaborations |
| Small logo at the top of the vertical label strip | Label, bottle | Established |

The brand-kit history contains a commit "delete logo with wrong domain" (2022). A version with a different domain existed and was deliberately withdrawn.

## Preferred version

| Situation | Use |
|---|---|
| Anything printed | `Copernicus Logo.pdf` |
| On white or light backgrounds (screen) | `Copernicus Logo@4x.png` / `@2x.png` |
| On dark backgrounds | `Copernicus Logo@4x.png`. The light-grey disc carries itself on dark backgrounds, so no inverted version is needed or allowed |
| On photos | Only on a calm, even area. Otherwise put the logo on a white panel first |
| Avatars, platforms that crop to a circle | `Copernicus Logo wbg@4x.png` |

### Print quality limit

The portrait in the master PDF is vector, but **the red cap is an embedded raster of 312 × 126 px**. At 300 ppi the cap stays sharp up to a logo width of about **45 mm**. For larger prints (posters, banners, merchandise), the cap will look soft. The coaster artwork (`assets/coasters/VZ…pdf`) contains a higher-resolution cap (935 × 376 px), so the designer can make a high-resolution master. This is an open question for the designer. Don't upscale it yourself.

## Size

| | Minimum | Basis |
|---|---|---|
| Print | **10 mm** diameter | The label uses the logo at roughly 12–13 mm (estimated from label proportions) |
| Screen | **48 px** diameter | The portrait and red cap stay recognisable |

The URL in the logo is **not legible below about 40 mm / 300 px**. When the URL matters, set it separately as text in Source Code Pro. *(minimums are proposals derived from existing usage)*

## Clear space

Keep a clear space around the disc of at least **25% of the disc diameter** on all sides, free of text, edges and other graphics. *(proposal: no clear-space rule existed)*

```
┌───────────────────────────────┐
│           ¼ d                 │
│     ┌───────────────┐         │
│ ¼ d │    ( logo )   │  ¼ d    │
│     │   diameter d  │         │
│     └───────────────┘         │
│           ¼ d                 │
└───────────────────────────────┘
```

## Correct use

- Original file, proportions locked, upright.
- On white, silver, light grey, black or a calm dark photo.
- Centred, or at the top of a vertical strip as on the label.
- Next to a partner logo of the same visual size, separated by a thin `×`.

## Incorrect use

The six official rules ([README](../README.md#logo-dos-and-donts)), plus derived ones:

| ✗ Don't | Why |
|---|---|
| Stretch or squash it | Official rule 1 |
| Rebuild it with other font weights | Official rule 2 |
| Type "Copernicus" in a font instead of using the logo | Official rule 3 |
| Rotate or tilt it | Official rule 4 |
| Add drop shadows, glows, gradients, outlines, bevels | Official rule 5 |
| Place it on a busy photo or pattern (including the QR grid) | Official rule 6 |
| Recolour the cap, make the portrait sepia or colour, invert it | Derived |
| Crop the circle, or put it in a square or hexagon | Derived |
| Redraw or AI-generate the portrait or cap | Derived |
| Edit the URL text | Derived |

[`brand-overview.html`](../brand-overview.html#logo) shows these examples visually.
