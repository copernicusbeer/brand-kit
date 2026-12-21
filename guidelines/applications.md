# Applications

How the identity works per medium. **Established** means it exists and has been used. Templates are in [`assets/templates/`](../assets/templates/).

## Label (established)

Reference: [`assets/timestamps/Etiket definitief.jpeg`](../assets/timestamps/). Left to right, on a silver gradient, all type black:

1. **Vertical strip:** small logo, **COPERNICUS** rotated 90° in bold Source Code Pro, then "IPA Craft Beer (Cont. E 33 cl. Alc. 5,5% vol. Cat I)".
2. **Legal block:** ingredients in English and Dutch with allergens underlined, brewery, best-before date, address, pregnancy and recycling marks. Helvetica-style sans.
3. **QR grid:** 24 codes, 4 × 6.

New batches and brewers *(proposal)*: keep the layout and change only the variable data (brewery, date, batch, ABV, volume). A local brewer adds their name in the legal block, not as a second logo. Check local labelling law. On cans, test that the codes scan on the curve.

## Coaster (established)

Round, double-sided, 109 mm ([`assets/coasters/`](../assets/coasters/)). Front: the logo, full circle. Back: the bottle on a QR code, with *"What if drinking beer would make the world a better place?"* set around it in bold Source Code Pro. New coasters may swap in another QR-page question.

## Coupon (established)

A4 sheet of 12 ([`assets/free-drinks@12x.pdf`](../assets/free-drinks@12x.pdf)). Headline "Drink a Copernicus for free." in bold Source Code Pro, the bottle overlapping the text, and a red CTA block (CMYK 0/87/82/0) in white uppercase Helvetica Neue Medium.

## Website

Live at [www.copernicusbeer.xyz](https://www.copernicusbeer.xyz) (source: [copernicusbeer/website](https://github.com/copernicusbeer/website)). New pages follow [STYLE.md](../STYLE.md) and [`tokens/`](../tokens/):

- White background, a calm reading column, one big mono question per screen.
- Headings in bold Source Code Pro, body in Roboto, buttons in Web Red that turn black on hover.
- QR pages: `#QR07` title, owner line, the question, the **LET'S DRINK TO THAT!** button, the info box.
- Keep the `/qr01/` … `/qr24/` paths working: they are printed on bottles.
- Respect `prefers-reduced-motion`, and keep text readable before any animation loads.

## Social media

**Square post (established).** Bas's Canva template, used on X in 2024 ([`social-new-beer-2024.webp`](../assets/examples/social-new-beer-2024.webp), [`social-are-we-early-2024.webp`](../assets/examples/social-are-we-early-2024.webp), [`social-septembeer-2024.webp`](../assets/examples/social-septembeer-2024.webp)). Template: [`social-square.html`](../assets/templates/social-square.html) variant D. Top to bottom, all centred on white:

1. **Logo** with the black outer ring, about 21% of the width, about 7% from the top.
2. **Headline** in bold Source Code Pro, black, on two to three short lines. A question or a short statement ("Are we early?", "There is a new beer on the block."). A one-word pun may be set in capitals, with the beer part in red ("SEPTEM**BEER**").
3. **Button**: a red block of about 37% of the width with small rounded corners, and a short CTA in white uppercase sans, regular weight ("CHECK BOOTH", "BEERMONTHS!").
4. **URL** `www.copernicusbeer.xyz` in small Source Code Pro regular, directly below the button.

Measured from the posts: the button red is about `#FA3131` (JPEG, so approximate; probably Canva's `#FF3131`). The button font is Helvetica Now according to Casper Roerdinkholder (August 2025, not verified). Both are in [open questions](../references/open-questions.md) 6 and 11. For new posts, use Web Red and Roboto 500 until those are decided.

*(proposal)*

- **Avatar:** `Copernicus Logo wbg@4x.png`.
- **Photo post:** a real photo, with a short headline on a calm area or a white band.
- **Story (1080 × 1920):** the vertical wordmark strip on the left, the question on the right.
- At most two hashtags. Handle `@copernicusbeer`.

## Event posters

The 2022–2023 event graphics were made with NFT Playground Amsterdam and use its yellow and green. For Copernicus-led events *(proposal)*: white, silver or a darkened real photo; a huge mono title (letter blocks like "COP NOV FST" are fine); a question as subtitle; date, time and place in small mono; red only for the date or CTA; a small logo.

## Presentations *(proposal)*

16:9, white. Title slide: logo and one question. One idea per slide, real photos. Last slide: "Cheers to Copernicus. Huzzah!" and how to join.

## Merchandise *(proposal: none exists yet)*

The logo (at most 45 mm until a high-resolution master exists) or one question in bold mono, black on white or white on black. Plain red caps and round logo stickers are fine. No all-over prints, no QR grids as decoration on clothing, no mascots.

## Screen or print

| | Screen | Print |
|---|---|---|
| Red | Web Red `#DE300D` | Coupon Red CMYK 0/87/82/0 |
| Black | `#000000`; body text `#737373` | K100 for text |
| Mono | Source Code Pro | Source Code Pro |
| Sans | Roboto | Helvetica Neue |
| Logo | `@2x` / `@4x` PNG | PDF, at most 45 mm |
