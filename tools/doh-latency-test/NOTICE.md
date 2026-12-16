# DoH Latency Test: source and license notice

This folder contains a single-file bundle of DoH Latency Tester (`race`).

- Title: DoH Latency Tester (repository name `race`)
- Author: Viktor45 and contributors
- Source: https://github.com/viktor45/race
- License: GPL-3.0 (full text in `LICENSE.txt`).
- Icon font: Material Symbols Outlined (a text subset for the 9 icons used by the page), from Google Material Design Icons, Apache License 2.0, https://github.com/google/material-design-icons.

## What changed for the bundle

- The page is now one `index.html` file. The upstream `src/theme.js`, `src/style.css`, `src/script.js` and `data/servers.txt` are inlined.
- The upstream `index.html` loads CSS and JavaScript as separate files from `src/`. Those files are inlined in the same order.
- The Google Fonts stylesheet link is replaced by an embedded subset font (base64 WOFF2) and the base `.material-symbols-outlined` CSS rule. No request is made to Google Fonts.
- The Content Security Policy meta tag, web manifest link, favicon and touch icon links are removed, because those files are not present next to the single HTML file. The page now runs with no CSP restriction.
- Service worker registration and the "update available" PWA logic are removed, because there is no `sw.js` next to the single file. The install button is not used.
- The About panel no longer says "no data is sent anywhere". It now says that the test sends DNS queries only to the DoH servers in the list.
- The About panel says the install button is not used in this copy, and the "200+ public DoH resolvers" wording becomes "public DoH resolvers", because the inlined list is the repository's full `data/servers.txt` (1,220 lines).

Everything else (test logic, resolver parsing, timeouts, export and share buttons) is unchanged.

## Network use

The page sends HTTPS requests only to the DoH resolver URLs in the test list. It also uses the browser's Share API if you click Share. No analytics or other third-party requests are added.
