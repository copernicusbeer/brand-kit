# Brand applications

How to apply the identity to each medium. Each section notes what is **established** (exists and has been used) and what is **proposed**. Reusable HTML templates are in [`assets/templates/`](../assets/templates/).

## Website (established)

The live site ([copernicusbeer.vercel.app](https://copernicusbeer.vercel.app/), source: `copernicusbeer-website`) is plain HTML/CSS, white, single column, max 800px.

- Header: text wordmark **COPERNICUS BEER** (Roboto Mono 600, 21px, `#3A3A3A`, uppercase) on the left and a hamburger menu on the right. The menu opens large mono links (36px, grey, red on hover).
- Navigation: Home · Beer DAO · Manifest · Beer Brew Program · Order & pickup · Drink here.
- Hero: bottle in front of the QR grid, then a big mono headline: "Cheers to Copernicus. Huzzah!"
- Headings maroon, body grey, buttons red → black on hover.
- QR pages: `#QR07` title, owner line, big question, red button "LET'S DRINK TO THAT!", info box.
- Footer: mono 13px, links to X/Twitter, Telegram, email, privacy.

When building new pages or sites, reuse `tokens/` and copy the component patterns in [`tokens/design-tokens.json`](../tokens/design-tokens.json).

## Social media

*(proposal, based on the 2022–2023 event graphics and the label)*

- **Profile picture:** `Copernicus Logo wbg@4x.png` (the circle crops cleanly).
- **Square post (1080 × 1080):** white background, one bold mono question, a small logo bottom-centre or bottom-left. Template: [`assets/templates/social-square.html`](../assets/templates/social-square.html).
- **Photo post:** a real event photo, optionally with a short mono headline on a calm area or on a white band. No logo on busy areas.
- **Story (1080 × 1920):** vertical COPERNICUS wordmark strip on the left (like the label), question on the right.
- Hashtags at most two; handle `@copernicusbeer`.

## Event announcements and posters

**Established:** the 2022–2023 event graphics (`event-novemberfest-2022.webp`, `event-crypto-octoberfest-2023.webp`) were made with partner NFT Playground Amsterdam: event photo, big spaced mono letters, small logo. They borrow NFT Playground's yellow/green.

**Proposed for Copernicus-led events:**
- White or silver background, or a darkened event photo.
- Huge mono title. Optionally split into blocks of letters, the way the events did ("COP NOV FST").
- One question as a subtitle.
- Practical info in mono: date, time, place, link.
- Red only for the CTA or the date.
- Logo small, with clear space.
- Template: [`assets/templates/event-poster.html`](../assets/templates/event-poster.html) (A-series portrait).

## Beer labels and packaging (established)

Reference: [`assets/timestamps/Etiket definitief.jpeg`](../assets/timestamps/) (final label, timestamped).

Layout, left to right:
1. **Vertical strip:** small logo at the top, then **COPERNICUS** rotated 90° in bold Source Code Pro, then "IPA Craft Beer (Cont. E 33 cl. Alc. 5,5% vol. Cat I)" in small mono.
2. **Legal block (rotated):** ingredients in English and Dutch with allergens underlined, the brewery, the best-before date, the producer address, plus the pregnancy and recycling pictograms. Set in Helvetica-style sans.
3. **QR grid:** 24 QR codes, 4 × 6.

Background: silver metallic gradient. All type black.

**Rules for new batches or brewers** *(proposal)*:
- Keep the layout. Change only the variable data: brewery, best-before date, batch, ABV, volume.
- A local brewer may add their brewery name in the legal block, not as a second logo.
- Special editions may replace the QR grid visually (like the caps grid) but must still give each holder their place.
- Check local labelling law (allergens, alcohol %, deposit/"statiegeld", recycling marks).
- Cans: same structure wrapped around. Test that the QR codes still scan on the curve.

## Beer coasters (established)

Reference: [`assets/coasters/`](../assets/coasters/). Round, double-sided, 109 mm (309 pt), Illustrator, 12 May 2022.

- **Front (VZ):** the logo portrait with cap, full bleed in the circle, plus the URL.
- **Back (AZ):** the bottle on a large QR code, with the question *"What if drinking beer would make the world a better place?"* set in a circle in bold Source Code Pro, plus the URL.

New coasters *(proposal)*: keep the circular question. Variants may swap in another QR-page question.

## Coupons and vouchers (established)

Reference: [`assets/free-drinks@12x.pdf`](../assets/free-drinks@12x.pdf). A4 sheet of 12 coupons, InDesign, April 2022.

- Headline "Drink a Copernicus for free." in bold Source Code Pro, with the bottle overlapping the text.
- Red CTA block (CMYK 0/87/82/0), white uppercase Helvetica Neue Medium: "'PAY' WITH THIS COUPON AND ENJOY THE WORLD'S FIRST DECENTRAL BEER."
- URL rotated along the side in mono.

## Merchandise

*(proposal: no merchandise exists in the source material)*

- **T-shirts / totes:** the logo (≤ 45 mm unless a high-resolution master is made; see [logo.md](logo.md#print-quality-limit)) on the chest, or a single question in bold mono. Black on white or white on black. Red only from the cap.
- **Bottle opener / caps:** red caps are part of the identity. A plain red cap is fine.
- **Stickers:** a round logo sticker. A QR sticker that links to a QR page.
- Avoid: all-over prints, the QR grid as a pattern on clothing (it must scan or it's noise), new mascots.

## Presentations

*(proposal)*

- 16:9, white background, mono headlines, sans body.
- **Title slide:** logo centred, one question underneath.
- **Section slides:** one big statement or question, nothing else.
- **Content slides:** max one idea per slide. Use real photos.
- **Last slide:** "Cheers to Copernicus. Huzzah!" plus how to join.
- Template: [`assets/templates/presentation-slide.html`](../assets/templates/presentation-slide.html).

## Community communications

Telegram, DAO proposals, holder letters: plain text first. Use mono for headings if the platform supports formatting. Structure and examples are in [communication.md](communication.md#dao-communications). Token-holder letters may be in Dutch.

## Digital vs. print: quick reference

| | Screen | Print |
|---|---|---|
| Red | Web Red `#DE300D` | Coupon Red CMYK 0/87/82/0 |
| Black | `#000000` (text often `#737373` grey) | K100 for text, rich black only for large areas |
| Mono | Roboto Mono (current website) or Source Code Pro | Source Code Pro |
| Sans | Roboto | Helvetica Neue |
| Logo | `@2x` / `@4x` PNG | PDF (≤ 45 mm for a sharp cap) |
