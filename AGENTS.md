# Instructions for AI agents working in this repository

This repository is the **Copernicus Beer brandkit**, the single source of truth for the brand.

When asked to create anything for Copernicus Beer (website, poster, post, presentation, copy):

1. Read [`AI-INSTRUCTIONS.md`](AI-INSTRUCTIONS.md) first. It is self-contained.
2. Use values from [`tokens/`](tokens/) (colours, typography, layout). Don't invent new ones.
3. Use logo files from [`assets/logos/`](assets/logos/) and fonts from [`assets/fonts/`](assets/fonts/). Never redraw or generate the logo.
4. Check your output against [`DESIGN-RULES.md`](DESIGN-RULES.md) and the quick test in [`VOICE.md`](VOICE.md#quick-test).
5. Start from [`assets/templates/`](assets/templates/) where one fits.

When maintaining this repository:

- **Never modify** original assets: `assets/logos/`, `assets/coasters/`, `assets/timestamps/` and `assets/free-drinks@12x.pdf`. Verify with `shasum -a 256 -c SHA256SUMS` inside `assets/logos/` and `assets/coasters/`.
- Mark new statements as established (with a source) or as a proposal.
- Add unresolved questions to [`references/open-questions.md`](references/open-questions.md) instead of guessing.
- Keep JSON valid (`python3 -m json.tool tokens/<file>.json`).
- No build tools or dependencies. Markdown, JSON, HTML and CSS only.
