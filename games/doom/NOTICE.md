# Doom (Freedoom): source and license notice

This folder bundles a browser Doom engine and free game data into one HTML file.

## Engine (GPL-2.0)

- Embedded files: `websockets-doom.js` (gzip + base64) and `websockets-doom.wasm` (gzip + base64).
- Upstream repository: https://github.com/danborden1/doom-web (single-page launcher and packaging).
- Engine source lineage (from the upstream README): unmodified build artifacts from `Saketh-Chandra/doom-wasm-pwa` at `5b1e1fe7385b6f0b19d60dece6adbf88f6842e20` (gh-pages, built from revision `a77edfd8bbc7`), a fork of `cloudflare/doom-wasm`, a WebAssembly port of `chocolate-doom/chocolate-doom`.
- License: GNU GPL v2. Full text in `LICENSE.txt`.

## Game data (BSD-3-Clause)

- Embedded file: `freedoom1.wad` (gzip + base64), from Freedoom 0.13.0, unmodified bytes.
- Freedoom is a free-content replacement for Doom's game data and contains no id Software content.
- License: BSD-3-Clause; full text in `FREEDOOM-LICENSE.txt`; credits in `FREEDOOM-CREDITS.txt`.
- Project: https://freedoom.github.io/

## SHA-256 of the unmodified source files before compression

- freedoom1.wad: 7323bcc168c5a45ff10749b339960e98314740a734c30d4b9f3337001f9e703d
- websockets-doom.wasm: 4a55e4381d374b9bf347116e8c6f52547bb990fd7fc28a5e21af354830f80f78
- websockets-doom.js: f8670d5e86cc7a96426b56da7a164b46473879f2338f2fe24c192cb1628a30b1
- default.cfg: eacd68e8e254bd250bc559c1535ab88df437340d0460cae6085f5f29b49fb6e2

## What changed for the bundle

- The CSS, markup, touch controls and boot log are from `danborden1/doom-web`'s `index.html`.
- The four files are embedded as gzip + base64 blocks inside the HTML. On load, the page decodes and decompresses them in the browser, passes the WASM bytes to Emscripten, and writes the WAD and config into the engine's in-memory filesystem. No network request is made for game data or the engine.
- `-nomusic` is kept from the upstream launcher; sound effects still use the browser audio API.

## Running

Open `index.html` in a current desktop browser. Wait for **TAP TO START**, then click it. Arrow keys move and turn, Ctrl fires, Space opens doors and uses switches, and the on-screen buttons work on touch screens.
