# Image Diff

A single-file, offline image comparison tool. No dependencies, no uploads: everything runs in your browser.

**Live:** https://krellow.github.io/image-diff/

## Modes
- **Slider**: drag the handle to reveal A (left) vs B (right)
- **Difference blend**: per-pixel |A − B| with a Boost control; black = identical
- **Pixel diff**: changed pixels in red, with sensitivity, anti-aliasing tolerance and a % changed readout
- **Blink**: hold the mouse button (or the B key) to show B, release for A

Also: zoom/pan, changed-region boxes with next/previous navigation (N / P), and Save/Copy of the diff PNG.

## Usage
Open `index.html` in any modern browser, or serve it from any static host. Drop, paste or pick two images.

## License
MIT
