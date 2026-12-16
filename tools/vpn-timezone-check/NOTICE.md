# VPN Time Zone Check: source and license notice

This folder contains an adapted version of VPN-Detect.

- Title: VPN-Detect
- Author: Richard Antal Nagy (dubniczky)
- Source: https://github.com/dubniczky/VPN-Detect
- License: MIT, Copyright (c) 2022 Richard Antal Nagy. Full text in `LICENSE.txt`.

## What changed

The upstream repository is a small browser script (`detect.js`) plus demo pages. The script calls `api.ipgeolocation.io` with an API key and compares the browser time zone with the IP location time zone. An API key cannot be shipped in a static copy, so this folder has a new page with these changes:

- The IP lookup uses the keyless public endpoint `https://ipwho.is/` instead of `api.ipgeolocation.io`. The response gives the public IP, city/region/country and time zone.
- The page shows the browser time zone, browser UTC offset now, public IP, IP location, IP time zone and IP UTC offset side by side.
- The verdict has a visible warning: a match does not prove that no VPN or proxy is active, and a mismatch is a heuristic (possible VPN, proxy, remote desktop or changed clock settings), not proof.
- The page loads nothing from third parties except the single `ipwho.is` request when you click "Run check".
- No analytics, no API key, no external CSS or scripts.

The license and author credit are kept. The upstream time zone comparison concept is used; the page HTML, CSS and JavaScript are new.
