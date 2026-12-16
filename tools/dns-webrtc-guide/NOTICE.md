# DNS-over-HTTPS and WebRTC Leaks guide: source and license notice

This folder contains a standalone copy of the guide by PC Privacy Tools.

- Title: DNS-over-HTTPS and WebRTC Leaks
- Author: PC Privacy Tools
- Source: https://github.com/privacy-tools-web/dns-webrtc-guide
- License: MIT (Copyright (c) 2026 PC Privacy Tools). Full text in `LICENSE.txt`.

## What changed for the standalone copy

- The Umami analytics script (`cloud.umami.is`) was removed. The upstream repository README says the project has no analytics, but the HTML contained a tracking tag.
- `@font-face` rules were removed. They pointed to web-font files that are not present in the repository, so browsers would otherwise request missing files.
- Internal links were changed: the home link points to the collection landing page, and the old `dns-leak-test` link points to the collection's EgressLens page.
- A `<title>` element was added, because the upstream HTML has none.
- An HTML comment at the top records the source and these changes.

No scripts remain external; the page works offline from `file://`.
