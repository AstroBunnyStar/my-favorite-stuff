# DNS Speed Test (dns-test): source and license notice

This folder contains a single-file copy of DNS Test, a browser DNS resolver speed test.

- Title: DNS Test
- Author: yt1988
- Source: https://github.com/yt1988/dns-test
- License: MIT (Copyright (c) 2026 yt1988). Full text in `LICENSE.txt`.

## What changed for the bundle

- The site CSS, WOFF2 fonts, logos, resolver icons (33 PNG files), English language data, application script and share module are inlined into `index.html`.
- The resolver icons are stored in `window.__ICON_MAP__`; the winner badge and share card code was changed to read that map instead of `/icons/<id>.png`.
- The language-folder redirect is disabled, so the page stays in English from a local file.
- Root-relative links point to the live site; the home link points to the collection landing page.
- A small inline guard rejects root-absolute `fetch()` calls (for example `/cdn-cgi/trace`, `/_ms/me` and `/tokyo.json`) when the page is opened from `file://`. With no web server those requests would hit `file:///C:/...` and fail. All public DoH resolver queries still run.
- No analytics or tracking code was added. The app's existing public probes and one-time token requests are unchanged.

The page works from `file://`; internet access is required for the DNS measurements.
