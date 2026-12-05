# Image Diff

A single-file, offline image comparison tool. No dependencies, no uploads: everything runs in your browser.

**Live:** https://krellow.github.io/image-diff/

## Modes
- **Slider**: drag the handle to reveal A (left) vs B (right)
- **Split**: A and B side by side with synced zoom and pan
- **Fade**: drag on the image to cross-dissolve between A and B
- **Blink**: hold the mouse button (or the B key) to show B, release for A
- **Difference**: per-pixel |A − B| with a Boost control; black = identical

## Export
Save the slider sweep or fade as an **MP4** (H.264, needs a browser with WebCodecs), with 1×–10× repeat. Short silent MP4s are what WhatsApp sends as "GIFs", so the export can be shared there directly.

## Also
**Auto-align** detects the shift and, if needed, the stretch (independent width/height scale) of B relative to A and fits B to A, so Difference shows real changes instead of edge noise. Zoom and pan, light/dark theme, paste images with Ctrl+V, keyboard shortcuts (`?` button).

## Usage
Open `index.html` in any modern browser, or serve it from any static host. Drop, paste or pick two images.

## License
MIT
