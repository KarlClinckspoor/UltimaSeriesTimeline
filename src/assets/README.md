# Assets

Fonts served with the page. `build.py` inlines every `url(assets/…)` in `src/style.css` as a data URI, so `dist/index.html` stays a single file.

| File | What it is | Licence |
|---|---|---|
| `uncial-antiqua.woff2` | Uncial Antiqua (Latin subset), an uncial book hand, for titles and headings | Astigmatic (Brian J. Bonislawsky); SIL Open Font License 1.1, see `UncialAntiqua-OFL.txt` |
| `alegreya-sans-*.woff2` | Alegreya Sans 400, 400 italic, 500 and 700 (Latin subset), the body text, as on Ultima Cartographer | Juan Pablo del Peral, Huerta Tipográfica; SIL Open Font License 1.1, see `AlegreyaSans-OFL.txt` |

The parchment behind the views is drawn in CSS and an SVG filter (`src/style.css`, `src/index.html`); no image is used.
