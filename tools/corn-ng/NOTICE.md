# CornNG: source and license notice

This folder contains the built web app from CornNG, a browser proxy front end built on Ultraviolet.

- Title: CornNG
- Source: https://github.com/corn-unblocked/cornng-frontend
- License: AGPL-3.0 (full text in `LICENSE.txt`).
- Author credit: CornNG contributors; Ultraviolet by Titanium Network and contributors; BareMux and libcurl transport by Mercury Workshop contributors.

## What is in this folder

`index.html`, `404.html`, `embed.html`, `assets/`, `uv/`, `baremux/`, `baremod/`, `libcurl/`, `img/` and `favicon.ico` are copied unmodified from the repository's `dist/` build output. No files were edited. No analytics or extra trackers were added by this collection.

## How it works and what it needs

- CornNG registers a service worker (`uv/sw.js`) and uses the Ultraviolet proxy engine. Browsers only allow service workers on `https://` pages or on `http://localhost` / `http://127.0.0.1`. It does not work from `file://`.
- To use it, serve this folder with any static web server on localhost, or host the folder on an HTTPS static host.
- The app tries a built-in list of public Wisp relays when it starts (the list is inside `assets/index-*.js`; the readable source is `src/corn.ts` upstream). Wisp relays are third-party servers. Their operators can see the sites you browse through them, and any relay can go offline at any time.
- In testing, several listed relays failed (DNS errors, 521/301 responses), and the auto-probe found at least one working relay. Treat public relays as temporary and untrusted: do not log in to accounts or enter private data through them.
- A custom Wisp or Bare relay can be set in the app's settings panel.

## License notes

CornNG is AGPL-3.0. If you host a modified copy for others to use over a network, the AGPL requires you to offer the corresponding source code. The upstream source is linked above.
