# Fonts

| File | Family | Weights | License | Source |
|---|---|---|---|---|
| `SourceCodeVF-Upright.otf.woff2` | **Source Code Pro** (variable, upright) | 200–900 | SIL Open Font License 1.1, see [`SourceCodePro-OFL.md`](SourceCodePro-OFL.md) | [adobe-fonts/source-code-pro](https://github.com/adobe-fonts/source-code-pro) |
| `roboto-mono-latin.woff2` | Roboto Mono (variable, Latin subset) | 100–700 | Apache License 2.0 ([Google Fonts](https://fonts.google.com/specimen/Roboto+Mono/license)) | copernicusbeer-website `assets/fonts/` |
| `roboto-latin.woff2` | Roboto (variable, Latin subset) | 300–700 | See [Google Fonts](https://fonts.google.com/specimen/Roboto/license) | copernicusbeer-website `assets/fonts/` |

**Helvetica Neue** (print sans on the coupon and label) is a commercial font and is not included. Use Roboto or Arial as a fallback where Helvetica Neue isn't installed.

For desktop apps (Figma, InDesign, Keynote), install Source Code Pro and Roboto from [Google Fonts](https://fonts.google.com/) or the Adobe repository. The `.woff2` files here are for web use.

## CSS

```css
/* paths relative to the repository root */
@font-face {
  font-family: "Source Code Pro";
  font-weight: 200 900;
  font-display: swap;
  src: url("assets/fonts/SourceCodeVF-Upright.otf.woff2") format("woff2");
}
@font-face {
  font-family: "Roboto Mono";
  font-weight: 100 700;
  font-display: swap;
  src: url("assets/fonts/roboto-mono-latin.woff2") format("woff2");
}
@font-face {
  font-family: "Roboto";
  font-weight: 300 700;
  font-display: swap;
  src: url("assets/fonts/roboto-latin.woff2") format("woff2");
}
```
