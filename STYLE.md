# Visual identity

The look of Copernicus Beer. Values in this document are mirrored in machine-readable form in [`tokens/`](tokens/). Hard rules are collected in [DESIGN-RULES.md](DESIGN-RULES.md). For a visual overview, open [`brand-overview.html`](brand-overview.html).

## What makes it recognisably Copernicus

Six elements, in order of importance. All are established in the original artwork (2022):

1. **The portrait with the red cap.** A posterised black-and-white engraving of Nicolaus Copernicus wearing a red bottle cap as a hat, in a light-grey disc. The cap is the only colour.
2. **Black and white, one red.** Black ink on white or silver, plus a single red accent: the cap, a button, a CTA block or a circled word.
3. **Monospace type.** Bold monospace (Source Code Pro) for headlines and the vertical **COPERNICUS** wordmark. It reads like code, which fits the blockchain roots.
4. **The QR grid.** 24 QR codes in a 4 × 6 grid, one for each NFT holder. Shared ownership made visible.
5. **Questions as images.** Big questions set in type, like "What if drinking beer would make the world a better place?" set in a circle around a bottle.
6. **The amber bottle on white.** A long-neck brown bottle with a white or silver label and a red cap, photographed on pure white.

Remove the logo from a design and it should still feel like Copernicus because of points 2–6.

## Logo

Full guide: [guidelines/logo.md](guidelines/logo.md). In brief:

- **Master:** `assets/logos/Copernicus Logo.pdf` (transparent background). Use `Copernicus Logo wbg.*` for a square white background.
- The logo is a **circle**. It is never cropped, stretched, rotated, recoloured or given effects.
- It contains the URL `www.copernicusbeer.xyz` in Source Code Pro.

## Colour

Full data in [`tokens/colors.json`](tokens/colors.json), including RGB, CMYK, contrast and how each value was obtained.

### Core palette

| Swatch | Name | HEX | RGB | Use | Status |
|---|---|---|---|---|---|
| ![](assets/swatches/000000.svg) | **Ink** | `#000000` | 0 0 0 | Wordmark, headlines, QR codes, print text (CMYK 0/0/0/100) | exact |
| ![](assets/swatches/FFFFFF.svg) | **Paper** | `#FFFFFF` | 255 255 255 | Default background | exact |
| ![](assets/swatches/C81F21.svg) | **Cap Red** | `#C81F21` | 200 31 33 | The cap in the logo, the signature accent | sampled |
| ![](assets/swatches/DE300D.svg) | **Web Red** | `#DE300D` | 222 48 13 | Buttons, highlights, accents on screen | exact (website) |
| ![](assets/swatches/EF3436.svg) | **Coupon Red** | `#EF3436` | 239 52 54 | Red CTA block in print, **CMYK 0/87/82/0** | exact CMYK, converted HEX |
| ![](assets/swatches/470E0E.svg) | **Maroon** | `#470E0E` | 71 14 14 | Headings on the website | exact (website) |

### Neutrals

| Swatch | Name | HEX | RGB | Use |
|---|---|---|---|---|
| ![](assets/swatches/EBEBEB.svg) | Label Silver (light) | `#EBEBEB` | 235 235 235 | Label gradient highlight |
| ![](assets/swatches/E3E3E3.svg) | Label Silver | `#E3E3E3` | 227 227 227 | Label background |
| ![](assets/swatches/BABABA.svg) | Label Silver (shade) | `#BABABA` | 186 186 186 | Label gradient shade |
| ![](assets/swatches/F5F5F5.svg) | Logo Disc | `#F5F5F5` | 245 245 245 | Disc behind the portrait |
| ![](assets/swatches/3A3A3A.svg) | Wordmark Grey | `#3A3A3A` | 58 58 58 | Header text wordmark on the website |
| ![](assets/swatches/54595F.svg) | Slate | `#54595F` | 84 89 95 | Secondary text, info-box borders |
| ![](assets/swatches/737373.svg) | Text Grey | `#737373` | 115 115 115 | Body copy on screen |
| ![](assets/swatches/BBB7B7.svg) | Menu Grey | `#BBB7B7` | 187 183 183 | Inactive menu items (large text only) |
| ![](assets/swatches/D6D6D6.svg) | Line | `#D6D6D6` | 214 214 214 | Hairlines |
| ![](assets/swatches/F3F3F3.svg) | Field | `#F3F3F3` | 243 243 243 | Form fields |

### Functional

| Name | HEX | Use |
|---|---|---|
| Link Pink | `#CC3366` | Inline links on the website (from the Elementor kit; not in print. See open questions) |
| Focus / Error | `#DE300D` | Focus outline, form errors |
| Button hover | `#000000` | Buttons turn black on hover |

### Colour rules

- **Mostly black and white.** Red is an accent: aim for **10% or less** of a composition. *(proposal, based on all original material)*
- **One red per composition.** On screen use Web Red. In print use Coupon Red (CMYK 0/87/82/0). Cap Red belongs to the logo artwork.
- **White text on red:** fine on Cap Red (5.7:1) and Web Red (4.6:1). On Coupon Red (4.0:1) only use large or bold text, as the coupon does.
- The silver label is a **neutral metallic gradient** (`#E3E3E3` → `#EBEBEB` → `#BABABA`). This is the only gradient in the brand. Never add colour gradients.
- **Event colours are not brand colours.** The yellow-on-green "NFT PLG AMS" and yellow overlays on event photos belong to partner NFT Playground Amsterdam. Don't adopt them as Copernicus colours.

### Uncertainty

- **Cap Red** is sampled from a photographic raster with highlights and shadows. ±5 units is realistic.
- **Coupon Red** is exact as CMYK. The HEX depends on the colour profile used for conversion.
- **The website colours** (Maroon, Web Red, Text Grey, Slate, Link Pink) come from the 2022 WordPress/Elementor kit, not from the logo designer's files. Whether they are canonical is listed in [references/open-questions.md](references/open-questions.md).

## Typography

Full data in [`tokens/typography.json`](tokens/typography.json).

| Role | Typeface | Where it's established | Weights |
|---|---|---|---|
| **Brand mono** | **Source Code Pro** (Adobe, OFL) | Logo URL, label wordmark, coupon headline, coaster circle text | Bold for headlines and the wordmark, Regular for the URL |
| Web mono | Roboto Mono | Website headings, navigation, labels | 600 headings, 500 nav, 300 footer |
| Print sans | Helvetica Neue | Coupon CTA (Medium, caps); label small print (visual) | Medium |
| Web sans | Roboto | Website body, buttons, forms | 400 body, 500 buttons |

**Two monospaces.** The original artwork uses Source Code Pro. The website, rebuilt from a 2022 WordPress theme, uses Roboto Mono. They look alike at a glance. **Recommendation:** Source Code Pro for anything new in print, packaging, logo lock-ups and social graphics. Keep Roboto Mono on the existing website until the DAO decides (open question).

### Type scale (website, established)

| Style | Font | Size | Line height | Notes |
|---|---|---|---|---|
| Display / hero | Mono 600 | 42–94px (fluid) | 1.2 | Letter-spacing −1.6px |
| H1 | Mono 600 | 40px (32px mobile) | 1.2 | Maroon |
| H2 | Mono 600 | 32px (25.6px mobile) | 1.2 | Maroon |
| H3 | Mono 600 | 28px | 1.2 | Maroon |
| Lead | Mono 600 | 24px (19.2px mobile) | 1.5 | Manifesto lines, intros |
| Question | Mono 600 | 30px (20.8px mobile) | 1.5 | QR page question |
| Body | Sans 400 | 16px | 1.5 | Text Grey |
| Button | Sans 500 | 18px | 1 | Uppercase copy |
| Label | Mono 600 | 16px | 1.4 | Forms, FAQ |
| Small | Mono 300 | 13px | 1.5 | Footer |

### Type rules

- Headlines in **bold monospace**, sentence case. Questions keep their question mark.
- Body text in a clean sans (Roboto on screen, Helvetica Neue in print).
- **COPERNICUS** as a vertical, bold, uppercase wordmark is a label element. It is not a replacement for the logo.
- No serif, script, display or "crypto/tech" fonts.

## Layout and composition

Established patterns, from the website and the original print work:

- **Centred and calm.** A single centred column (max 800px on the web), a centred product or logo, lots of white space.
- **Grids of equal things.** The 4 × 6 QR grid; the 4 × 3 coupon sheet; galleries of square tiles. Repetition stands for the many owners.
- **Vertical wordmark plus content block.** The label puts a narrow vertical strip (logo, COPERNICUS, product info) next to a large grid. Reuse this for banners and posters.
- **Circles.** Logo disc, coaster, caps, the red circle drawn around a key word. Circles stay circles. Rectangles have square corners or a small 5px radius.
- **Type as image.** One big question can be the whole visual.
- **Photo with dark overlay.** For CTA bands, use a photo darkened to ~55% brightness with white mono text on top.

## Graphic elements

| Element | Description | Source |
|---|---|---|
| QR grid | 24 black QR codes, 4 × 6, on white or silver | Label, home image |
| Vertical wordmark | COPERNICUS, bold mono caps, reading bottom-to-top | Label, bottle |
| Circular text | A sentence set around a circle, monospace bold | Coaster (front) |
| Red highlight circle | Hand-drawn red ellipse around one word, stroke ≈ 6px | Website headline |
| Red CTA block | Rounded red rectangle, white uppercase sans | Coupon |
| Info box | 2px slate border, mono text | QR pages |
| Dotted price leader | Name ······ price | Order page |
| Caps grid | 24 bottle caps replacing the QR codes, one revealing a QR | Beer DAO animation |

## Iconography and illustration

- **No icon set is established.** The website uses only a hamburger menu, a small ownership icon on QR pages and partner logos.
- **Illustration** = the posterised greyscale engraving style of the logo portrait. If new illustration is needed, follow that: greyscale, high contrast, engraving or woodcut feel, with red only for a cap or highlight. *(proposal)*
- Icons, if needed: simple line icons in black, 2px stroke, no fills, no colour. *(proposal)*

## Photography

Full guide: [guidelines/photography.md](guidelines/photography.md). In short: real people at real tables, warm light, bottles in hands; product on pure white; the brewing process. No stock-photo smiles.

## Accessibility

- Body text ≥ 16px on screen. Text Grey `#737373` on white is 4.7:1 (AA).
- Never put essential text in Menu Grey `#BBB7B7` or Line `#D6D6D6`.
- Respect `prefers-reduced-motion` (the website disables all animation).
- QR codes must stay scannable: black on white or light silver, quiet zone intact, never below 15 mm in print *(proposal)*.
