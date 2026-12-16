# Site Reachability Check: source and license notice

This folder contains an adapted single-file copy of Host Reachability Check.

- Title: Host Reachability Check (page title here: Site Reachability Check)
- Author: Robert Alexander (robalexdev / ralexander-phi)
- Source: https://github.com/robalexdev/host-reachability-check
- License: MIT, Copyright (c) 2021 Robert Alexander. Full text in `LICENSE.txt`.
- Upstream repository is archived.

## What changed

- The page is now one `index.html` file. The readable upstream script (`assets/index.js`) is inlined.
- The GoatCounter analytics script (`https://alexsci.goatcounter.com/count`) and its `data-goatcounter` tag are removed. No analytics remain.
- The upstream page fetched its monitor list from `monitor.json` and loaded a separate 217 KB Bulma stylesheet from a subfolder. This copy embeds a small curated monitor list (`MONITOR_CONFIG`) and a short inline stylesheet that covers the classes the script uses. The Google Fonts import from the Bulma file is also gone.
- The monitor list is new: 11 popular-site icon checks plus one deliberate control (`blocked-check.invalid`) that must show "down". Icon checks load `favicon.ico` from each site without CORS, so they work from a static page.
- A "Test any URL" form is added. It uses `fetch(url, { mode: 'no-cors' })` with an 8 second timeout. The result text states clearly that this is not proof: with `no-cors` the browser hides the status code and body, so a captive portal or filter page can also answer.
- The About text links to the upstream repository and says how this copy was adapted.

## Network use

- Each icon check loads `https://<site>/favicon.ico` every 60 seconds with a cache-busting query string.
- The custom URL field requests the URL you type, in `no-cors` mode.
- No analytics or other third-party requests are added.
