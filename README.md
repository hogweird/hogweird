Mostly Rust and TypeScript, usually graphics or something that runs in a browser.

Two I've actually put time into:

[vector-raster-wasm](https://github.com/hogweird/vector-raster-wasm) — a little 2D renderer I
wrote to understand how anti-aliasing and strokes really work, compiled to wasm so I could race it
against Canvas2D. This one I'm happy with.

[ai-vector-extract](https://github.com/hogweird/ai-vector-extract) pulls vector paths out of
Illustrator and PDF files and writes SVG. Layers, artboards and gradients work. What's not done:
text comes out as rough boxes (no real glyph outlines yet), tiling patterns get drawn as flat grey,
and encrypted PDFs just error out. The text part has been on my list for a while.

The rest of my repos are scratch-an-itch things, a couple half-finished.

If something's broken, open an issue. I usually get to them on weekends.
