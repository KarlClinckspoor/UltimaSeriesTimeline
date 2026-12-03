# Assets

Taken from [Ultima Cartographer](https://karlclinckspoor.github.io/UltimaCartographer/), so the two sites share a look. `build.py` inlines every `url(assets/…)` in `src/style.css` as a data URI, so `dist/index.html` stays a single file.

| File | What it is | Source / licence |
|---|---|---|
| `parchment.png` | A sheet torn at the edges, used as the frame of the timelines and tables | Ultima Underworld's blank automap (Origin Systems; Ultima is a trademark of Electronic Arts) |
| `underworld.woff2` | The Underworld's pixel serif, for headings. Sharp only at 15, 30 and 45px | Built from Ultima Underworld's font files (Origin Systems) |
| `alegreya-sans-*.woff2` | Alegreya Sans 400, 400 italic, 500 and 700 (Latin subset), the body text | Juan Pablo del Peral, Huerta Tipográfica; SIL Open Font License 1.1, see `AlegreyaSans-OFL.txt` |
