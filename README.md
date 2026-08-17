# Ink Ripples

A small single-page canvas toy: click or drag on the screen to drop color into
a dark pool of water. Each touch spawns a glowing ripple that expands and
fades, leaving a soft colored stain behind. The palette drifts slowly through
the rainbow over time, so no two sessions look the same.

## Running it

No build step or dependencies — just open `index.html` in a browser:

```bash
open index.html
```

Or serve it locally:

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

## Controls

- **Click / tap / drag** — spawn ripples
- **save image** — download the current stain as a PNG
- **clear** — wipe the canvas
