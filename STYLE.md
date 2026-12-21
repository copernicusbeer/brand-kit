# Visual identity

How Copernicus Beer looks. Values are mirrored as data in [`tokens/`](tokens/). The hard rules are in [DESIGN-RULES.md](DESIGN-RULES.md). For a visual version, open [`brand-overview.html`](brand-overview.html).

## What makes it Copernicus

Six elements from the original 2022 artwork, in order of importance:

1. **The portrait with the red cap.** A posterised engraving of Nicolaus Copernicus wearing a red bottle cap. The cap is the only colour. See [guidelines/logo.md](guidelines/logo.md).
2. **Black, white, one red.** Ink on white or silver, plus one red accent.
3. **Bold monospace.** Source Code Pro for headlines and the vertical **COPERNICUS** wordmark. It reads like code, which fits the blockchain roots.
4. **The QR grid.** 24 QR codes, 4 × 6, one per owner. See [guidelines/qr-codes.md](guidelines/qr-codes.md).
5. **Questions as images.** One big question set in type can be the whole visual.
6. **The amber bottle on white.** Long-neck, red cap, silver label.

Remove the logo and a design should still feel like Copernicus because of points 2–6.

## Colour

Mostly black and white. Red is an accent: about **10% or less** of a composition, and **one red per composition**.

| | Name | HEX | Use | Source |
|---|---|---|---|---|
| ![](assets/swatches/000000.svg) | **Ink** | `#000000` | Headlines, wordmark, QR codes, text | label, coupon (K100) |
| ![](assets/swatches/FFFFFF.svg) | **Paper** | `#FFFFFF` | Default background | label, coupon |
| ![](assets/swatches/DE300D.svg) | **Web Red** | `#DE300D` | The red on screen: buttons, highlights | website, exact |
| ![](assets/swatches/EF3436.svg) | **Coupon Red** | `#EF3436` · CMYK 0/87/82/0 | The red in print | coupon, exact CMYK |
| ![](assets/swatches/C81F21.svg) | **Cap Red** | `#C81F21` | The cap in the logo only. Don't pick it for type or fills | logo, sampled |
| ![](assets/swatches/470E0E.svg) | **Maroon** | `#470E0E` | Optional deep red for large dark areas | website, exact |
| ![](assets/swatches/E3E3E3.svg) | **Label Silver** | `#E3E3E3` | Label background, quiet panels, hairlines | label, sampled |
| ![](assets/swatches/EBEBEB.svg) | Silver light | `#EBEBEB` | Highlight of the label gradient | label, sampled |
| ![](assets/swatches/BABABA.svg) | Silver shade | `#BABABA` | Shade of the label gradient | label, sampled |
| ![](assets/swatches/737373.svg) | **Text Grey** | `#737373` | Body text on screen (4.7:1 on white) | website, exact |
| ![](assets/swatches/54595F.svg) | **Slate** | `#54595F` | Secondary text, borders | website, exact |

- **White on red:** fine on Web Red (4.6:1) and Cap Red (5.7:1). On Coupon Red (4.0:1) use only large or bold text.
- **One gradient:** the neutral silver of the label (`#E3E3E3` → `#EBEBEB` → `#BABABA`). Never colour gradients.
- **Partner colours are not ours.** NFT Playground's yellow and green, or Dutch Blockchain Week's orange, belong to those partners.
- The three reds may be unified into one official red. See [open questions](references/open-questions.md).

## Typography

| Role | Typeface | Weights |
|---|---|---|
| **Headlines, wordmark, labels, quotes** | **Source Code Pro** (Adobe, SIL OFL) | 700 headlines, 400–600 small labels |
| **Body, buttons** on screen | **Roboto** | 400 body, 500 buttons |
| **Body, small print** in print | **Helvetica Neue** (Roboto or Arial as fallback) | Medium |

Source Code Pro is in the logo URL, the label wordmark, the coupon headline and the coaster. It is the only monospace. The 2022 website used Roboto Mono; don't use it for new work.

**Rules**

- Headlines in **bold monospace, sentence case**. Questions keep their question mark. Tighten large headlines slightly (about −0.03em).
- **COPERNICUS** in bold capitals, rotated 90° on a vertical strip, is a label element. It never replaces the logo.
- Body text 16–18 px, line height 1.5.
- No serif, script, display or "tech" fonts. No new typefaces.

**Scale** *(proposal)*

| Style | Font | Size | Line height |
|---|---|---|---|
| Display | Source Code Pro 700 | 40–96 px, fluid | 1.05 |
| H1 | Source Code Pro 700 | 40 px (32 mobile) | 1.15 |
| H2 | Source Code Pro 700 | 32 px (26 mobile) | 1.2 |
| Question / lead | Source Code Pro 600 | 24–30 px | 1.35 |
| Body | Roboto 400 | 16–18 px | 1.5 |
| Button | Roboto 500, uppercase | 18 px | 1 |
| Small | Source Code Pro 400 | 13 px | 1.5 |

## Layout

- **Calm and centred.** One focal point, lots of white space, a reading column of about 800 px.
- **Grids of equal things.** The 4 × 6 QR grid, the 4 × 3 coupon sheet. Repetition stands for the many owners.
- **The label layout.** A narrow vertical strip (logo, rotated COPERNICUS, product line) next to a large content block. Reuse it for banners and posters.
- **Circles stay circles.** Logo, coaster, caps, the red highlight circle. Rectangles have square corners or a 5 px radius.
- **Photo bands.** Darken a real photo to about 45–55% brightness and set white text on top.

## Graphic elements

| Element | Description |
|---|---|
| QR grid | 24 black QR codes, 4 × 6, on white or silver |
| Vertical wordmark | COPERNICUS, bold mono capitals, reading bottom-to-top |
| Circular text | One sentence set around a circle in bold mono (coaster) |
| Red highlight circle | Hand-drawn red ellipse around one word, stroke about 6 px |
| Button | Web Red, white uppercase Roboto 500, 5 px radius, black on hover |
| Info box | 2 px Slate border, mono text (QR pages) |
| Caps grid | 24 bottle caps, one revealing a QR code |

**Illustration** *(proposal)*: follow the logo portrait: greyscale, high contrast, engraving feel, red only for a cap or a highlight. **Icons**, if needed: black line icons, 2 px stroke, no fills.

## Accessibility

- Body text at least 16 px. Text Grey on white is 4.7:1 (AA). Never use silver for essential text.
- Respect `prefers-reduced-motion`.
- QR codes stay scannable: black on white or light silver, intact quiet zone.
