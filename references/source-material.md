# Source material

Everything in this brandkit is derived from the sources below. Audit carried out on 15 December 2026.

## 1. Original artwork

**Repository:** [github.com/zineatoo/Copernicus](https://github.com/zineatoo/Copernicus), commit `fc991d4`. Read-only source; nothing there was changed.

| File | Created | Tool | Notes |
|---|---|---|---|
| `Copernicus Logo.pdf` | 5 May 2022 | Illustrator 26.2 | 384 × 384 pt. Vector portrait; cap embedded as a 312 × 126 px raster; URL in SourceCodeVariable-Roman |
| `Copernicus Logo wbg.pdf` | 5 May 2022 | Illustrator 26.2 | Same, on a white square |
| `Copernicus Logo(.|@2x|@4x).png` | — | — | 193 / 770 / 1538 px, transparent |
| `Copernicus Logo wbg(.|@2x|@4x).png` | — | — | Same sizes, white background |
| `VZ Copernicus Bierviltje_Rond_Dubbelzijdig.pdf` | 12 May 2022 | Illustrator 26.2 | Coaster front: logo. Greyscale (K) vectors; cap raster 935 × 376 px |
| `AZ Copernicus Bierviltje_Rond_Dubbelzijdig.pdf` | 12 May 2022 | Illustrator 26.2 | Coaster back: bottle, QR code, circular question in SourceCodeVariable-Roman |

Copies are in `assets/logos/` and `assets/coasters/` with SHA-256 checksums.

## 2. This repository before the brandkit

[github.com/copernicusbeer/brand-kit](https://github.com/copernicusbeer/brand-kit), last commit before this work: `a3da841`.

| File | Notes |
|---|---|
| `README.md` | Logo do's and don'ts (six rules) and timestamp explanation. Rules preserved in README and DESIGN-RULES |
| `assets/free-drinks@12x.pdf` | "Drink a Copernicus for free" coupon sheet. InDesign 17.2, 22 Apr 2022, A4. Fonts: SourceCodeVariable-Roman, HelveticaNeue-Medium. Colours: CMYK 0/87/82/0 (red), 0/0/0/100, 0/0/0/0 |
| `assets/timestamps/Copernicus Logo.pdf` (+ `.ots`) | Identical to the master logo in zineatoo/Copernicus |
| `assets/timestamps/Etiket definitief.jpeg` (+ `.ots`) | Final label, 1600 × 799 px. Best before 22-03-2023, brewed at De Noord-Hollandse Bierbrouwerij, Uitgeest |
| `assets/timestamps/free-drinks@12x.pdf` (+ `.ots`) | Identical to `assets/free-drinks@12x.pdf` |

History notes: commit `4410127` "delete logo with wrong domain" shows that an earlier logo variant with a different domain was withdrawn.

None of these files were modified.

## 3. Website

**Live:** [copernicusbeer.vercel.app](https://copernicusbeer.vercel.app/) (intended domain: www.copernicusbeer.xyz).
**Source:** the `copernicusbeer-website` repository (static HTML/CSS), commit `ad0f408`. It is a 2026 migration of the original WordPress/Elementor site, with styles measured from that site.

Pages studied: Home, Beer DAO (`/holders/`), Manifest, Beer Brew Program (`/cbbp/`), Order & pickup, Drink here, Contact, QR01–QR24, Novemberfest 2022, Crypto Octoberfest 2023, NFC 24/25, Copernicus × Devil's Share, and the QR-pages index.

Extracted:
- **Colours** from `style.css` `:root`: `--primary #470e0e`, `--accent #de300d`, `--text #737373` (originally #7a7a7a), `--secondary #54595f`, `--link #cc3366`, `--muted #bbb7b7`, `--field-bg #f3f3f3`, `--line #d6d6d6`, `.brand #3a3a3a`. The stylesheet comment says: "Colours and type follow the original Elementor global kit."
- **Typography:** Roboto Mono (100–700 variable) and Roboto (300–700 variable), self-hosted. Sizes, weights and line heights from `style.css`.
- **Components:** button, QR info box, price list, highlight circle, CTA band.
- **Copy:** all headlines, the manifest, FAQ, QR questions, event copy, CTAs.
- **Images:** product mockups, event photography (Maarten de Bruijn, 2022), event graphics, label animation. Selected copies are in `assets/examples/`.

## 4. Token-holder input

**Letter from Bas to fellow token holders (Dutch, 2026)**, supplied by the commissioner of this brandkit. Bas designed Copernicus' first communication; the website credits the logo design to basvanderpaardt.com.

The letter is **not reproduced verbatim** because this repository is public and the letter was addressed to token holders. Its content is incorporated with attribution in:
- [BRAND.md §4](../BRAND.md#4-the-core-idea-as-restated-by-the-original-designer-established) (core idea) and [§11](../BRAND.md#11-the-copernicus-check) (the Copernicus check)
- [MANIFEST.md](../MANIFEST.md#the-manifest-in-three-lines) (the three-line summary)
- [guidelines/qr-codes.md](../guidelines/qr-codes.md) (meaning of the QR codes, visitor route, commercial-use proposal)

The letter cites a Notion page, "Copernicus Beer Thinking", describing the original concept. That page requires a login and **was not consulted**.

## 5. How values were obtained

| Value | Method | Reliability |
|---|---|---|
| Website colours, sizes, weights | Read literally from `style.css` | Exact |
| Coupon red CMYK 0/87/82/0 | Parsed PDF content-stream colour operators | Exact |
| Coupon red `#EF3436` | Rendered by Poppler (`pdftoppm`) and sampled | Profile-dependent |
| Cap red `#C81F21` | Colour quantisation of the cap area in `Copernicus Logo@4x.png` | Approximate |
| Label silver `#E3E3E3` / `#EBEBEB` / `#BABABA` | Pixel samples from `Etiket definitief.jpeg` | Approximate (JPEG) |
| Logo disc `#F5F5F5` | PDF fill operator 0.961 0.961 0.96 | Exact |
| Fonts in PDFs | `pdffonts` | Exact (font names) |
| Font on the label | Visual comparison (JPEG has no font data) | Likely, not verified |
| Logo dimensions / raster sizes | `sips`, `pdfinfo`, `pdfimages` | Exact |

## 6. Third-party assets

- **Source Code Pro** (`assets/fonts/SourceCodeVF-Upright.otf.woff2`): downloaded from [adobe-fonts/source-code-pro](https://github.com/adobe-fonts/source-code-pro) (release branch), SIL OFL 1.1. License included.
- **Roboto / Roboto Mono** (`assets/fonts/roboto*.woff2`): copied from the website repository (Latin subsets).
- **Copernicus portrait reference** (`assets/examples/reference-copernicus-portrait.webp`): historic painting, public domain, as used on the website.
