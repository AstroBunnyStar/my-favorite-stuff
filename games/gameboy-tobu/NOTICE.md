# Game Boy emulator with Tobu Tobu Girl: source and license notice

This folder contains a single-file page with the GameBoy-Online emulator and the homebrew Game Boy game Tobu Tobu Girl.

## Emulator: GameBoy-Online

- Title: GameBoy Online (JavaScript GameBoy Color Emulator)
- Author: Grant Galitz (taisel)
- Source: https://github.com/taisel/GameBoy-Online
- License: MIT, Copyright (C) 2010 - 2016 Grant Galitz. The repository has no separate `LICENSE` file; the MIT text from its `README.md` is copied into `LICENSE-gameboy-online.txt`.

## Game: Tobu Tobu Girl

- Title: Tobu Tobu Girl (Game Boy, 2017)
- Author: Tangram Games (Simon Larsen and contributors)
- Source code: https://github.com/SimonLarsen/tobutobugirl
- ROM copy used: `tobutobugirl.gb`, 262,144 bytes, SHA-1 below, from the WasmBoy test ROM folder: https://raw.githubusercontent.com/torch2424/wasmboy/master/test/performance/testroms/tobutobugirl/tobutobugirl.gb
- License: source code MIT, Copyright (c) 2017 Tangram Games (`LICENSE-tobu.txt`). All assets (images, text, sound and music) are licensed under Creative Commons Attribution 4.0 International (`LICENSE-CC-BY-4.0.txt`). Credit: Tangram Games, Tobu Tobu Girl, CC BY 4.0.
- The ROM is an unmodified build of the game provided for emulator testing.

## What changed for the single-file page

- The upstream `index.xhtml` is converted to one HTML file: the XHTML prolog is removed, self-closing non-void tags become normal end tags, and `<meta charset>` and `<meta viewport>` are added.
- `css/GameBoy.css` is inlined. Its six SVG background images are embedded as base64 data URIs, so no image files are needed.
- All 11 scripts from `js/` and `js/other/` are inlined in their original order, unchanged except that the `</script` text is escaped.
- The page title now names the game. The first script's `window.onload` also calls `initPlayer()` and `start(mainCanvas, atob(window.__ROM_BASE64))` to load the built-in ROM right after `windowingInitialize()`.
- The ROM is embedded as base64 in a script at the end of the body. The emulator code is unchanged and makes no network requests.

## Controls

Arrow keys = D-pad. X or J = A. Z, Q or Y = B. Enter = Start. Shift = Select. Esc = fullscreen. The File menu can also open a local `.gb` file or base64 ROM text, and the Settings menu has sound, color and speed options. Save states use browser `localStorage`.

## ROM SHA-1

`8a8f3c1f21f903ea5a7df8fc8b0a6aa5a602e150` (262,144 bytes).
