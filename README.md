# Ash RuDral Sans

Ash RuDral Sans is a Latin-script neo-grotesque sans-serif designed for body text at small to medium sizes.

It is a derivative of Inter by Rasmus Andersson, with its tall x-height and open apertures retained for legibility.

Its bespoke design reflects the distinct personality, signature writing style, and vision of its designer, Ash RuDral, expressed through custom-drawn letterforms.

It covers the Google Fonts Latin Core character set in two weights, Regular (400) and SemiBold (600), with SemiBold built to serve as the bold for emphasis and headings. Free and open source under the SIL Open Font License 1.1.

### Specs

| | |
|---|---|
| Weights | Regular 400, SemiBold 600 |
| Coverage | Google Fonts Latin Core |
| Formats | TTF, WOFF2 |
| Version | 5.4 |
| License | SIL Open Font License 1.1 |

### Download

Get the latest files from the [Releases](https://github.com/ashrudral/ash-rudral-sans/releases/latest) page, or from the [official page](https://www.ashrudral.com).

### Usage on the web

```css
@font-face {
  font-family: "Ash RuDral Sans";
  src: url("AshRuDralSans-Regular.woff2") format("woff2");
  font-weight: 400;
  font-display: swap;
}
@font-face {
  font-family: "Ash RuDral Sans";
  src: url("AshRuDralSans-SemiBold.woff2") format("woff2");
  font-weight: 600;
  font-display: swap;
}
```

With both faces declared, bold text (`<strong>`, headings) uses SemiBold instead of a browser-faked bold. Add `font-synthesis: none;` if you want to guarantee that.

### Desktop apps

Install both TTF files. If an app's bold button doesn't switch to SemiBold, choose SemiBold from the font style list.

### Credits and license

Copyright © 2024 Ash RuDral (https://www.ashrudral.com/).
Based on Inter by Rasmus Andersson. Copyright 2016 The Inter Project Authors (https://github.com/rsms/inter).

Licensed under the SIL Open Font License, Version 1.1. See [OFL.txt](OFL.txt) or https://openfontlicense.org.
