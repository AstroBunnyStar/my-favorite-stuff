# Thwaite on JSNES: source and license notice

This folder contains one HTML file that runs the NES game Thwaite in a browser.

## Game: Thwaite

- Title: Thwaite, version 0.04 (missile-defense puzzle game).
- Author: Damian Yerrick (program, graphics, music); extra music by Ludwig van Beethoven.
- Source: https://github.com/pinobatch/thwaite-nes
- ROM download: https://github.com/pinobatch/thwaite-nes/releases/tag/v0.04 (`thwaite.nes`, 24,592 bytes, SHA-256 a2df24d9c9f72e56c2fdc4c703becc47a5700ad0158da8208247635ebeb3779c)
- License: GNU GPL v3 or later. Full text in `LICENSE-thwaite.txt`. The game manual in `THWAITE-README.md` and the upstream `USAGE.html` include the same notice and credits.
- The ROM is embedded unmodified as base64 inside `index.html`.

## Emulator: JSNES

- JSNES 3.1.0, a JavaScript NES emulator by Ben Firshman and contributors.
- Source: https://github.com/bfirsh/jsnes
- License: Apache License 2.0. Full text in `LICENSE-jsnes.txt`.
- The minified browser bundle (`dist/jsnes.min.js` from the `jsnes@3.1.0` npm package) is embedded in `index.html`.

## What was added

The page wrapper, styles, controls legend, buttons and fullscreen support are original to this collection. The ROM is unmodified. Two small audio-related changes keep one-file play reliable: the JSNES bundle reads the worklet source with a FileReader data: URL instead of a blob: URL (Chrome blocks blob: worklets from file://), and the page wrapper disables JSNES audio-underrun catch-up frames so emulation stays paced by requestAnimationFrame. Game logic is unchanged. No network request is needed to play.
