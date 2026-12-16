# EgressLens: source and license notice

This folder contains a single-file copy of EgressLens, an IP leak test.

- Title: EgressLens
- Author: yt1988
- Source: https://github.com/yt1988/egresslens
- License: MIT (Copyright (c) 2026 yt1988). Full text in `LICENSE.txt`.

## What changed for the bundle

- The site CSS, WOFF2 fonts, logos, English language data, application script and share module are inlined into `index.html`.
- The language-folder redirect is disabled, so the page stays in English from a local file.
- Decorative country flags (normally loaded from `/flags/`) are omitted; the flag helper returns an empty string.
- Root-relative links point to the live site; the home link points to the collection landing page.
- A small inline guard rejects root-absolute `fetch()` calls (for example `/cdn-cgi/trace` and `/_ms/...`) when the page is opened from `file://`. With no web server those requests would hit `file:///C:/...` and fail. All cross-origin public probes still run.
- No analytics or tracking code was added. The app's existing public probes and one-time token requests are unchanged.

The page works from `file://`; internet access is required for the probes.
