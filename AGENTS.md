# Instructions for AI agents

This repository is the **Copernicus Beer brandkit**.

**To make something for Copernicus Beer** (site, poster, post, slides, copy):

1. Read [AI-INSTRUCTIONS.md](AI-INSTRUCTIONS.md). It is self-contained.
2. Take values from [`tokens/`](tokens/). Don't invent colours or sizes.
3. Use logo files from [`assets/logos/`](assets/logos/) and fonts from [`assets/fonts/`](assets/fonts/). Never redraw or generate the logo.
4. Start from [`assets/templates/`](assets/templates/) where one fits.
5. Check the result against [DESIGN-RULES.md](DESIGN-RULES.md).

**To maintain this repository:**

- Never modify `assets/logos/`, `assets/coasters/`, `assets/timestamps/` or `assets/free-drinks@12x.pdf`. Verify with `shasum -a 256 -c SHA256SUMS` in `assets/logos/` and `assets/coasters/`.
- Give each fact one home and link to it. Mark new statements as established (with a source) or as a proposal.
- Add undecided questions to [references/open-questions.md](references/open-questions.md) instead of guessing.
- Keep JSON valid (`python3 -m json.tool tokens/<file>.json`). No build tools.
