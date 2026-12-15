# AI image prompts

Reusable prompts for image generators (Midjourney, DALL·E / GPT-image, Imagen, Firefly, Flux, Stable Diffusion…).

## Ground rules

1. **AI never makes the logo, label, QR codes or bottle branding.** Generate the scene, then **composite the real assets** from `assets/` on top. Image models produce fake, unscannable QR codes and garbled text, and both damage the brand.
2. **No text in generated images.** Add headlines afterwards in Source Code Pro / Roboto Mono.
3. **Real beats generated.** For community content, use real event photos first (see [guidelines/photography.md](guidelines/photography.md)). Use AI for backgrounds, moods, concepts and mock-ups.
4. **Label AI imagery honestly** where platforms or context require it. Never present a generated crowd as a real Copernicus event.
5. **No minors, no drunkenness, no drink-driving contexts.**

## Style suffix

Append this to any prompt to keep the house style:

```text
minimal composition, generous white space, black and white with a single red accent, clean studio or natural warm light, high contrast, editorial, calm, no text, no logos, no QR codes, no lettering
```

Negative prompt (for tools that support it):

```text
text, letters, words, logo, watermark, QR code, barcode, label text, neon, glow, gradient background, purple, blue cyberpunk, bitcoin coin, rocket, lambo, circuit board, matrix code, hologram, 3d render of crypto coins, splash, foam explosion, crowd of models, minors, drunk, messy, cluttered
```

## Prompts

### 1. Product: bottle on white (for compositing the real label)

```text
A single amber brown long-neck beer bottle with a plain red crown cap and a blank white paper label, standing upright, front view, centered on a pure white seamless background, subtle condensation droplets, soft shadow beneath, studio product photography, sharp focus, minimal, black and white environment with the red cap as the only color accent, no text, no logo
```

Use: place the real label (`assets/timestamps/Etiket definitief.jpeg`) on the blank label area, or use the existing mockups in `assets/examples/` instead.

### 2. Community: conversation at the table

```text
Candid documentary photo of a small group of adults in their 30s to 50s talking animatedly around a wooden pub table in a warm Amsterdam café at evening, brown long-neck beer bottles with red caps in hands, round beer coasters on the table, warm tungsten light, natural grain, leaning in mid-conversation, authentic and unposed, shallow depth of field, no visible logos or text
```

### 3. Event: festive evening, Dutch street

```text
Evening street scene in central Amsterdam, a small white food truck with warm string lights, people standing with beer bottles chatting, canal houses behind, wet cobblestones reflecting light, documentary style, warm and inviting, no readable signs or text
```

### 4. Brewing: decentralised production

```text
Close-up of a brewer's hands pouring hops into a stainless steel brewing kettle in a small craft brewery, industrial light, steam, honest documentary style, neutral steel and grey tones, a single red valve as color accent, no text
```

### 5. Concept: the Copernican shift (background or poster visual)

```text
Minimal black and white illustration in the style of a 16th-century copper engraving: a heliocentric diagram of planets orbiting a central sun, fine hatching lines, generous white margins, high contrast, the central sun rendered as a simple red circle as the only color, editorial poster background, no text
```

### 6. Concept: many owners, one network

```text
Top-down black and white photograph of 24 red beer bottle caps arranged in a perfect 4 by 6 grid on a white surface, one cap flipped over, minimal, high contrast, studio light, no text
```

(Echoes the caps-grid animation on the Beer DAO page.)

### 7. Concept: starlings (QR24)

```text
A murmuration of thousands of starlings forming one flowing shape against a pale grey evening sky over flat Dutch polder land, black birds on light sky, minimal, monochrome, calm, wide composition with empty space for a headline, no text
```

### 8. Engraving-style portrait for editorial use (NOT a logo)

```text
Black and white posterized engraving-style portrait of a Renaissance astronomer with shoulder-length curly hair, high contrast, light grey background, editorial illustration, no text
```

⚠️ Only for editorial illustrations clearly separate from the logo. **Never** add a red bottle cap to a generated portrait. That is the logo, and it must come from the original file.

### 9. Social background: QR-grid mood (no real codes)

```text
Abstract minimal black and white pattern of 24 equal square tiles in a 4 by 6 grid with generous white gutters, flat, graphic, print-like, lots of white space, no text, no QR codes
```

Then **replace the tiles with the real QR codes** from the label, or use `assets/examples/home-bottle-qr-grid.webp`.

## Post-production checklist

- [ ] Real logo file composited, with clear space, on a calm area
- [ ] Headline added in bold monospace, black or white
- [ ] Only one red in the image
- [ ] No garbled AI text or fake QR codes left anywhere
- [ ] People look 25+ and are not drunk
- [ ] Image is labelled as AI-generated where relevant
