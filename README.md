# Copernicus Beer Brandkit

> **What if drinking beer would make the world a better place?**

This is the single source of truth for the **Copernicus Beer** brand: what we stand for, how we look, how we sound, and how you (or your AI assistant) can create things that are recognisably Copernicus.

Copernicus Beer is a craft IPA and a DAO. Since 2022 it has been owned by up to 24 NFT holders, each with a QR code on the label, who can each brew the beer locally. Brand assets, guidelines, design tokens and AI instructions all live here.

👉 **Start with the visual overview: [`brand-overview.html`](brand-overview.html)** (open it in a browser, or host the repo on GitHub Pages or Vercel).

---

## Quick start

| I want to… | Go to |
|---|---|
| Understand the brand | [BRAND.md](BRAND.md) · [MANIFEST.md](MANIFEST.md) |
| Use the logo | [guidelines/logo.md](guidelines/logo.md) · files in [`assets/logos/`](assets/logos/) |
| Pick colours and fonts | [STYLE.md](STYLE.md) · [`tokens/`](tokens/) · [`assets/fonts/`](assets/fonts/) |
| Know what is never allowed | [DESIGN-RULES.md](DESIGN-RULES.md) |
| Write copy | [VOICE.md](VOICE.md) · [guidelines/communication.md](guidelines/communication.md) |
| Make a poster, post, slide or label | [guidelines/applications.md](guidelines/applications.md) · [`assets/templates/`](assets/templates/) |
| Understand the 24 QR codes | [guidelines/qr-codes.md](guidelines/qr-codes.md) |
| Choose photos | [guidelines/photography.md](guidelines/photography.md) |
| Brief an AI | [AI-INSTRUCTIONS.md](AI-INSTRUCTIONS.md) · [AI-CONTEXT.md](AI-CONTEXT.md) |
| Generate images with AI | [AI-IMAGE-PROMPTS.md](AI-IMAGE-PROMPTS.md) |
| See good and bad examples | [AI-EXAMPLES.md](AI-EXAMPLES.md) |
| Check where something comes from | [references/source-material.md](references/source-material.md) |
| See what still needs deciding | [references/open-questions.md](references/open-questions.md) |

## The brand in five lines

1. **Beer with meaning.** The bottle is an invitation to talk about ownership, collaboration and power.
2. **Owned together.** 24 NFTs, 24 QR codes on the label, one Copernicus Beer DAO.
3. **Brewed anywhere.** Any token holder can brew it locally.
4. **Black, white, one red.** Bold monospace type, the QR grid, the portrait with the red cap.
5. **A friendly rebel at the pub table.** Ask a question, raise a glass: *Cheers to Copernicus. Huzzah!*

## Logo Do's and Don'ts

As Copernicus Beer DAO we have a strict policy on the use of logos and expression of the brand. This is because we believe it benefits the value of the brand.

Shown below are examples of how you _should_ and _should not_ use our brand logos (see them visualised in [`brand-overview.html`](brand-overview.html#logo)).

- Don't manipulate and stretch the logo.
- Don't use other font weights.
- Don't type out the logo in other fonts.
- Don't rotate the logo.
- Don't add gradients or effects.
- Don't place the logos on busy areas.

These six rules are the original, official brand constraints. Additional rules are in [DESIGN-RULES.md](DESIGN-RULES.md).

## Timestamps

In the folder `assets/timestamps` the assets are timestamped using the [opentimestamps.org](https://opentimestamps.org) website. The `.ots` file can be used to verify the timestamp.

| Timestamped file | What it is |
|---|---|
| `Copernicus Logo.pdf` | The master logo (identical to `assets/logos/Copernicus Logo.pdf`) |
| `Etiket definitief.jpeg` | The final label design |
| `free-drinks@12x.pdf` | The "Drink a Copernicus for free" coupon sheet |

These files are never modified.

## Repository structure

```text
brand-kit/
├── README.md               ← you are here
├── brand-overview.html     visual brand reference (open in a browser)
├── BRAND.md                identity: story, mission, values, positioning, the Copernicus check
├── MANIFEST.md             the manifest, verbatim
├── VOICE.md                tone of voice and writing rules
├── STYLE.md                visual identity: colour, type, layout, elements
├── DESIGN-RULES.md         the non-negotiables + pre-flight checklist
├── AI-INSTRUCTIONS.md      complete instructions for AI tools (incl. short system prompt)
├── AI-CONTEXT.md           the brand in 300 words for AI agents
├── AI-IMAGE-PROMPTS.md     prompts for image generators
├── AI-EXAMPLES.md          good vs bad applications
├── AGENTS.md               pointer for coding agents working in this repo
├── tokens/
│   ├── colors.json         colours with HEX, RGB, CMYK, contrast, source and certainty
│   ├── typography.json     families, styles, sizes, weights
│   └── design-tokens.json  layout, spacing, radius, components
├── guidelines/
│   ├── logo.md  qr-codes.md  photography.md  communication.md  applications.md
├── assets/
│   ├── logos/              original logo files (PDF master + PNGs), with checksums
│   ├── coasters/           original coaster artwork (front/back PDFs), with checksums
│   ├── fonts/              Source Code Pro, Roboto Mono, Roboto (web fonts + licences)
│   ├── examples/           reference images of the brand in use
│   ├── templates/          HTML templates: social post, event poster, slides
│   ├── swatches/           small colour swatches used in the docs
│   ├── timestamps/         timestamped originals + .ots proofs (untouched)
│   └── free-drinks@12x.pdf original coupon sheet (untouched)
└── references/
    ├── source-material.md  every source, and how each value was extracted
    └── open-questions.md   decisions that still need the DAO or the designer
```

## Using this kit with AI tools

- **Chat assistants (ChatGPT, Claude, Gemini):** paste [AI-INSTRUCTIONS.md](AI-INSTRUCTIONS.md) into the project instructions or knowledge, or paste only its *Short system prompt* into custom instructions. Add [AI-CONTEXT.md](AI-CONTEXT.md) for a compact version.
- **Coding agents (Claude Code, Copilot, Cursor):** point them at this repository. [AGENTS.md](AGENTS.md) tells them where to look. Ask: *"Create a landing page for our next event. Follow the brandkit."*
- **Image generators:** use [AI-IMAGE-PROMPTS.md](AI-IMAGE-PROMPTS.md). Never let AI draw the logo, label or QR codes. Composite the real files.
- **Design tools:** import values from [`tokens/`](tokens/). The JSON is plain and readable by Figma plugins, Style Dictionary or scripts.

## Established vs proposed

This kit separates facts from suggestions:

- **Established**: taken from the website, manifest, original artwork, label or token-holder statements, with the source given.
- **Proposal**: a formulation or rule written for this kit, consistent with the sources but **not yet approved by the DAO**.

Colour values are also marked **exact**, **sampled** or **converted**. See [references/source-material.md](references/source-material.md#5-how-values-were-obtained).

## Contributing

This brand belongs to its community. Improvements are welcome.

1. **Small fixes** (typos, broken links, clarifications): open a pull request.
2. **Changes to rules, colours, type or the manifest**: open an issue first. These are DAO decisions. Link the proposal or snapshot vote when it's decided.
3. **Answering an open question**: update [references/open-questions.md](references/open-questions.md), move it to *Resolved*, and update the files it affects (docs, `tokens/*.json`, `brand-overview.html`, AI files).
4. **New assets**: add originals with their source and date. Never overwrite files in `assets/logos/`, `assets/coasters/` or `assets/timestamps/`. Verify with `shasum -a 256 -c SHA256SUMS`.
5. Keep it simple: Markdown, JSON, HTML and CSS. No build steps, no dependencies.
6. Validate JSON before committing: `python3 -m json.tool tokens/colors.json`.

## Credits

- Logo and first communication: **Bas van der Paardt**
- Event photography (2022): **Maarten de Bruijn**
- Founder: **Hans Geldof**, with the token holders of the Copernicus Beer DAO
- Fonts: Source Code Pro by Adobe (SIL OFL); Roboto and Roboto Mono by Google

**Cheers to Copernicus. Huzzah!**
