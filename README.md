Mostly Rust and TypeScript, usually graphics or something that runs in a browser.

I tend to build the small version of a thing to understand how the real one works, then
leave it up in case it's useful to someone else.

A few I actually finished:

[vector-raster-wasm](https://github.com/hogweird/vector-raster-wasm) is a 2D renderer I wrote
to figure out how anti-aliasing and strokes actually work — compiled to wasm so I could race it
against Canvas2D in the browser. [ai-vector-extract](https://github.com/hogweird/ai-vector-extract)
pulls vector paths out of Illustrator and PDF files and writes SVG; I started it because nothing
I tried handled layers properly. [sandbox-escape-lab](https://github.com/hogweird/sandbox-escape-lab)
is the one I keep linking people — an honest look at how well the usual JS sandboxes hold up
(short version: node:vm doesn't). [wasm-plugin-host](https://github.com/hogweird/wasm-plugin-host)
is me messing with capability-based security: plugins only get the permissions they declare.

[prompt-regression](https://github.com/hogweird/prompt-regression) and
[cf-rate-limiter](https://github.com/hogweird/cf-rate-limiter) are more scratch-an-itch. The rate
limiter is a draft, don't ship it.

If something's broken, open an issue. I get to them on weekends.
