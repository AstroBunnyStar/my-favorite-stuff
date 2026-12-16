# 2048: source and license notice

This folder contains a single-file copy of 2048.

- Title: 2048
- Author: Gabriele Cirulli
- Source: https://github.com/gabrielecirulli/2048
- License: MIT (Copyright (c) 2014 Gabriele Cirulli). Full text in `LICENSE.txt`.

## What changed for the bundle

- `style/main.css` and the three Clear Sans WOFF fonts are inlined in a `<style>` block.
- The scripts from `js/` are inlined in their original order.
- Icon links that pointed to image files were removed, because those images are not part of the page.
- Game logic and text are unchanged.

The page needs no server and no network request.
