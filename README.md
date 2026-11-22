# XMAS 64 - A Retro Christmas Demo

A single-file, C64-style Christmas demo: 384x272 canvas, 16-colour C64 palette,
and a WebAudio three-voice chiptune. No build step, no dependencies.

Scenes: boot screen, intro (raster bars + sine scroller), trees, town, finale (Santa, fireworks, aurora).

## Run
Open `index.html` in a browser, or serve it: `python3 -m http.server`.
Click or press any key to start (browsers require a gesture for audio).

## Keys
| Key | Action |
|-----|--------|
| 1-5 | Jump to scene |
| M   | Mute |
| F   | Fullscreen |

## Hosting
Static file; works on GitHub Pages (serve from repo root).
