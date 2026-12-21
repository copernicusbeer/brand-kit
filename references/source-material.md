# Source material

Everything in this kit comes from the sources below. Audit: December 2026.

## 1. Original artwork

[github.com/zineatoo/Copernicus](https://github.com/zineatoo/Copernicus), commit `fc991d4` (read-only). Copies are in `assets/logos/` and `assets/coasters/` with SHA-256 checksums.

| File | Created | Notes |
|---|---|---|
| `Copernicus Logo.pdf` (+ `wbg`, PNGs) | 5 May 2022, Illustrator | 384 × 384 pt. Vector portrait; cap is a 312 × 126 px raster; URL in Source Code Pro |
| `VZ … Bierviltje_Rond_Dubbelzijdig.pdf` | 12 May 2022, Illustrator | Coaster front: logo. Cap raster 935 × 376 px |
| `AZ … Bierviltje_Rond_Dubbelzijdig.pdf` | 12 May 2022, Illustrator | Coaster back: bottle, QR code, circular question in Source Code Pro |

## 2. This repository before the kit

[copernicusbeer/brand-kit](https://github.com/copernicusbeer/brand-kit) up to commit `a3da841`, all files unchanged:

- `README.md`: the six official logo rules and the timestamp note.
- `assets/free-drinks@12x.pdf`: coupon sheet, InDesign, 22 April 2022, A4. Fonts: Source Code Pro, Helvetica Neue Medium. Colours: CMYK 0/87/82/0, K100, white.
- `assets/timestamps/`: master logo, final label (1600 × 799 px JPEG, brewed at De Noord-Hollandse Bierbrouwerij) and coupon, each with an OpenTimestamps proof.
- Commit `4410127` "delete logo with wrong domain": an earlier logo variant was withdrawn.

## 3. Websites

- **2022–2026:** the WordPress/Elementor site and its static migration. Source of the screen colours (Web Red, Maroon, Text Grey, Slate), the button and info-box patterns, the manifest text, the QR-page questions, event copy and photos (selected copies in `assets/examples/`).
- **2026:** the new site at [www.copernicusbeer.xyz](https://www.copernicusbeer.xyz) ([copernicusbeer/website](https://github.com/copernicusbeer/website)). Source of the current domain and the QR-page routes.

## 3a. Social posts

Three square posts from X @copernicusbeer (April, May and September 2024), made from Bas's Canva template. Copies are in `assets/examples/social-*-2024.webp`. The dates come from the X media IDs. Fonts and the Canva account: Casper Roerdinkholder, WhatsApp, 4 August 2025.

## 4. Token-holder input

A Dutch **letter from Bas to fellow token holders (2026)**. It is not reproduced, because this repository is public and the letter was addressed to holders. Its content is used with attribution in [BRAND.md](../BRAND.md#what-it-stands-for) (core idea, the Copernicus check) and [guidelines/qr-codes.md](../guidelines/qr-codes.md) (meaning of the codes, commercial-use proposal). The Notion page it cites was not consulted.

## 5. How values were measured

| Value | Method | Reliability |
|---|---|---|
| Screen colours | Read from the website stylesheet | Exact |
| Coupon Red CMYK 0/87/82/0 | PDF colour operators | Exact |
| Coupon Red `#EF3436` | Rendered with Poppler and sampled | Depends on the colour profile |
| Cap Red `#C81F21` | Colour quantisation of the cap in `Copernicus Logo@4x.png` | Approximate |
| Label silver | Pixel samples from the label JPEG | Approximate |
| Logo disc `#F5F5F5` | PDF fill operator | Exact |
| Fonts in PDFs | `pdffonts` | Exact |
| Font on the label | Visual comparison | Likely |
| Social button red `#FA3131` | Colour quantisation of the button in the 2024 X posts (JPEG) | Approximate |
| Social layout proportions | Measured on the 680 px posts | Approximate |

## 6. Third-party assets

- **Source Code Pro** (`assets/fonts/SourceCodeVF-Upright.otf.woff2`): [adobe-fonts/source-code-pro](https://github.com/adobe-fonts/source-code-pro), SIL OFL 1.1.
- **Roboto** (`assets/fonts/roboto-latin.woff2`): Latin subset, Apache 2.0.
- **Copernicus portrait** (`assets/examples/reference-copernicus-portrait.webp`): historic painting, public domain.
