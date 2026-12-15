# Portfolio · Carlos Caballero Panadero (FINER)

Live: https://finercarlos.github.io/portfolio/

Sports photography, social media design, AI content and digital marketing, in the same liquid-glass language as my [calling card](https://finercarlos.github.io/card/).

## Languages

The site opens in the visitor's device language: Spanish or French when the device is set to one of them, English for every other language. The ES / EN / FR switch in the top bar changes it and remembers the choice. A link can force a language with `?lang=es`, `?lang=en` or `?lang=fr`.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styles and behaviour |
| `lang.js` | Every word of the site and of the AbroadLink infographic, in ES, EN and FR |
| `img/` | Photos, designs, CV previews and the infographic in each language |
| `cv/` | CV in PDF (ES, EN, FR) |
| `al/` | AbroadLink project: infographic source (`infografia.html?lang=…`), thumbnails and the linked PDFs |
| `assets/` | Profile photo, favicon and the share preview image |
| `lib/qrcode.js` | QR generator (qrcode-generator 1.4.4, MIT, Kazuhiko Arase) |

## Editing text

Change the words in `lang.js`; the page picks them up on reload. To regenerate the infographic after editing its text, open `al/infografia.html?lang=es&static` (or `en`, `fr`) in Chrome at 2000 px wide and capture it. `static` turns the animation off so every card is visible in the capture.

## Publishing

GitHub Pages serves the `main` branch from the repository root. No build step.
