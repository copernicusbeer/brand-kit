# Copernicus Beer Brandkit

> **What if drinking beer would make the world a better place?**

The single source of truth for the **Copernicus Beer** brand: what we stand for, how we look and sound, and how you (or your AI assistant) make things that are recognisably Copernicus.

Copernicus Beer is a craft IPA and a DAO. Since 2022 it has been owned by up to 24 NFT holders. Each holder has a QR code on the label and may brew the beer locally.

👉 **Visual overview: [`brand-overview.html`](brand-overview.html)** (open it in a browser).

## The brand in five lines

1. **Beer with meaning.** The bottle is an invitation to talk about ownership, collaboration and power.
2. **Owned together.** 24 NFTs, 24 QR codes on the label, one Copernicus Beer DAO.
3. **Brewed anywhere.** Any token holder can brew it locally.
4. **Black, white, one red.** Bold monospace type, the QR grid, the portrait with the red cap.
5. **A friendly rebel at the pub table.** Ask a question, raise a glass: *Cheers to Copernicus. Huzzah!*

## Where to find what

| I want to… | Read |
|---|---|
| Understand the brand | [BRAND.md](BRAND.md) · [MANIFEST.md](MANIFEST.md) |
| Write copy | [VOICE.md](VOICE.md) · [guidelines/communication.md](guidelines/communication.md) |
| Pick colours, fonts and layout | [STYLE.md](STYLE.md) · [`tokens/`](tokens/) · [`assets/fonts/`](assets/fonts/) |
| Use the logo | [guidelines/logo.md](guidelines/logo.md) · [`assets/logos/`](assets/logos/) |
| Know what is never allowed | [DESIGN-RULES.md](DESIGN-RULES.md) |
| Understand the 24 QR codes | [guidelines/qr-codes.md](guidelines/qr-codes.md) |
| Make a post, poster, slide or label | [guidelines/applications.md](guidelines/applications.md) · [`assets/templates/`](assets/templates/) |
| Choose photos | [guidelines/photography.md](guidelines/photography.md) |
| Brief an AI | [AI-INSTRUCTIONS.md](AI-INSTRUCTIONS.md) · [AI-CONTEXT.md](AI-CONTEXT.md) · [AI-EXAMPLES.md](AI-EXAMPLES.md) · [AI-IMAGE-PROMPTS.md](AI-IMAGE-PROMPTS.md) |
| Check a source, or see what is undecided | [references/source-material.md](references/source-material.md) · [references/open-questions.md](references/open-questions.md) |

Each topic has one home. Other files link to it instead of repeating it.

## Logo do's and don'ts

As Copernicus Beer DAO we have a strict policy on the use of logos and expression of the brand, because we believe it benefits the value of the brand. These six rules are the original, official constraints:

- Don't manipulate and stretch the logo.
- Don't use other font weights.
- Don't type out the logo in other fonts.
- Don't rotate the logo.
- Don't add gradients or effects.
- Don't place the logos on busy areas.

See them visualised in [`brand-overview.html`](brand-overview.html#logo). The other rules are in [DESIGN-RULES.md](DESIGN-RULES.md).

## Using the kit with AI

- **Chat assistants (ChatGPT, Claude, Gemini):** paste [AI-INSTRUCTIONS.md](AI-INSTRUCTIONS.md) into the project instructions, or only its short system prompt into custom instructions.
- **Coding agents:** point them at this repository. [AGENTS.md](AGENTS.md) tells them where to look.
- **Image generators:** use [AI-IMAGE-PROMPTS.md](AI-IMAGE-PROMPTS.md). Never let an AI draw the logo, label or QR codes. Composite the real files.
- **Design tools:** import values from [`tokens/`](tokens/) (plain JSON).

## Established or proposed

The kit separates facts from suggestions:

- **Established**: taken from the website, manifest, original artwork, label or token-holder statements.
- **Proposal**: written for this kit, consistent with the sources, **not yet approved by the DAO**.

## Timestamps

`assets/timestamps/` holds originals timestamped with [opentimestamps.org](https://opentimestamps.org). Each `.ots` file verifies its timestamp. These files are never modified.

| File | What it is |
|---|---|
| `Copernicus Logo.pdf` | The master logo (identical to `assets/logos/Copernicus Logo.pdf`) |
| `Etiket definitief.jpeg` | The final label design |
| `free-drinks@12x.pdf` | The "Drink a Copernicus for free" coupon sheet |

## Contributing

The brand belongs to its community.

1. **Small fixes** (typos, links, clarity): open a pull request.
2. **Changes to rules, colours, type or the manifest** are DAO decisions. Open an issue first, and link the vote when it's decided.
3. **Answering an open question**: move it to *Resolved* in [open-questions.md](references/open-questions.md) and update the files it affects (docs, `tokens/`, `brand-overview.html`, AI files).
4. **New assets**: add originals with source and date. Never overwrite `assets/logos/`, `assets/coasters/` or `assets/timestamps/` (verify with `shasum -a 256 -c SHA256SUMS`).
5. Keep it plain: Markdown, JSON, HTML and CSS. No build steps.

## Credits

Logo and first communication: **Bas van der Paardt** · Event photography (2022): **Maarten de Bruijn** · Founder: **Hans Geldof**, with the token holders of the Copernicus Beer DAO · Fonts: Source Code Pro (Adobe, SIL OFL), Roboto (Google).

**Cheers to Copernicus. Huzzah!**
