# Fonts

| File | Family | Weights | License |
|---|---|---|---|
| `SourceCodeVF-Upright.otf.woff2` | **Source Code Pro** (variable) | 200–900 | SIL OFL 1.1, see [`SourceCodePro-OFL.md`](SourceCodePro-OFL.md). From [adobe-fonts/source-code-pro](https://github.com/adobe-fonts/source-code-pro) |
| `roboto-latin.woff2` | **Roboto** (variable, Latin subset) | 300–700 | Apache 2.0 ([Google Fonts](https://fonts.google.com/specimen/Roboto/license)) |

**Helvetica Neue** (print body and small print) is commercial and not included. Use Roboto or Arial where it isn't installed.

For Figma, InDesign or Keynote, install Source Code Pro and Roboto from [Google Fonts](https://fonts.google.com/). These `.woff2` files are for the web.

```css
/* paths relative to the repository root */
@font-face {
  font-family: "Source Code Pro";
  font-weight: 200 900;
  font-display: swap;
  src: url("assets/fonts/SourceCodeVF-Upright.otf.woff2") format("woff2");
}
@font-face {
  font-family: "Roboto";
  font-weight: 300 700;
  font-display: swap;
  src: url("assets/fonts/roboto-latin.woff2") format("woff2");
}
```
