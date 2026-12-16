# Lunamix Ultimate

A collection of 15 browser games and 12 browser-only anti-censorship tools, all free and open source. Each item lives in its own folder and runs without a build step or install. Most items are one HTML file; `tools/corn-ng/` is a multi-file static app that needs a web server (see below).

This collection is **new**. It sits entirely in `lunamix-ultimate/`. No existing file in the project root (or elsewhere on the drive) was deleted, moved or overwritten. Batch 1 (18 items) was added on 2026-12-15; batch 2 (9 more items) was added on 2026-12-16.

## Run it

1. Open `lunamix-ultimate/index.html` in a current browser.
2. Pick a game or tool, or open `games/<name>/index.html` or `tools/<name>/index.html` directly.
3. For the offline games, you can copy that one HTML file anywhere and open it. Extra license and notice files are not needed to play.
4. The network tools need an internet connection. See [Network and privacy](#network-and-privacy).

All pages except `tools/corn-ng/` work from `file://` URLs. `tools/sandstone/` and the two `yt1988` tools were tested this way.

`tools/corn-ng/` registers a service worker, and browsers only allow that on an HTTPS page or on `http://localhost` / `http://127.0.0.1`. To use it, serve `lunamix-ultimate/` with any static web server on localhost (for example `python -m http.server`) and open `/tools/corn-ng/index.html` from that server, or host the folder on an HTTPS static host. It does not work from `file://`.

## Layout

```
lunamix-ultimate/
├── index.html              landing page (this collection)
├── README.md               this file
├── games/
│   ├── 2048/               index.html + LICENSE.txt + NOTICE.md
│   ├── asteroids/          index.html + LICENSE.txt
│   ├── breakout/           index.html + LICENSE.txt
│   ├── chess/              index.html + LICENSE.txt
│   ├── doom/               index.html + LICENSE.txt + FREEDOOM-LICENSE.txt + FREEDOOM-CREDITS.txt + NOTICE.md
│   ├── frogger/            index.html + LICENSE.txt
│   ├── gameboy-tobu/       index.html + LICENSE-gameboy-online.txt + LICENSE-tobu.txt + LICENSE-CC-BY-4.0.txt + NOTICE.md
│   ├── leaf-leap/          index.html + LICENSE.txt
│   ├── minesweeper/        index.html + LICENSE.txt
│   ├── nes-thwaite/        index.html + LICENSE-jsnes.txt + LICENSE-thwaite.txt + THWAITE-README.md + NOTICE.md
│   ├── pacman/             index.html + LICENSE.txt
│   ├── snake/              index.html + LICENSE.txt
│   ├── space-invaders/     index.html + LICENSE.txt
│   ├── sunset-sprint/      index.html + LICENSE.txt
│   └── tetris/             index.html + LICENSE.txt
└── tools/
    ├── corn-ng/            static multi-file app: index.html, assets/, uv/, libcurl/, baremux/, baremod/, img/ + LICENSE.txt + NOTICE.md
    ├── dns-speed-test/     index.html + LICENSE.txt + NOTICE.md
    ├── dns-webrtc-guide/   index.html + LICENSE.txt + NOTICE.md
    ├── doh-latency-test/   index.html + LICENSE.txt + NOTICE.md
    ├── edns-resolver-probe/ index.html + LICENSE.txt
    ├── egresslens/         index.html + LICENSE.txt + NOTICE.md
    ├── offline-helper/     index.html + LICENSE.txt
    ├── sandstone/          index.html + LICENSE.txt
    ├── site-reachability/  index.html + LICENSE.txt + NOTICE.md
    ├── vpn-timezone-check/ index.html + LICENSE.txt + NOTICE.md
    ├── webrtc-leak-detector/ index.html + LICENSE.txt
    └── webrtc-stun-check/  index.html + LICENSE.txt + NOTICE.md
```

Single-file sizes range from 6.6 KB (`games/snake/index.html`) to 17.2 MB (`games/doom/index.html`). `tools/corn-ng/` is a folder of about 7 MB (its `index.html` is a 0.5 KB loader). The whole collection is about 32 MB.

## What was checked

Checked on 2026-12-15 (batch 1) and 2026-12-16 (batch 2) with headless Google Chrome on Windows, opening every page at a 1360×900 viewport. Batch 1 pages were opened from `file://`. Batch 2 pages were opened from `file://`, and `tools/corn-ng/` was served from a local HTTP server (`http://127.0.0.1`) under a subpath that matches this collection's folder layout. All 27 items loaded, and every item started or produced a result. No page has an uncaught page error.

| Item | Check performed | Result |
| --- | --- | --- |
| `games/2048` | Pressed arrow keys; tiles merged and a new tile appeared | Works |
| `games/tetris` | Clicked **Play**; moved, rotated and dropped a piece; score updated | Works |
| `games/chess` | Dragged/clicked e2 to e4; computer answered with a move | Works |
| `games/snake` | Enter started the game; arrow keys steered the snake | Works |
| `games/pacman` | Clicked **Start Game**; moved; score and remaining dots changed | Works |
| `games/asteroids` | Clicked **Start**; ship and rocks rendered; keys and Space handled | Works |
| `games/frogger` | Clicked **Start**; playfield and timer ran; keys handled | Works |
| `games/space-invaders` | Clicked **Start Game**; invaders, ship and shots rendered | Works |
| `games/minesweeper` | Board and timer rendered; buttons and clicks worked | Works |
| `games/breakout` | Clicked **Start Game**; launched the ball; bricks and score updated | Works |
| `games/doom` | Waited for **TAP TO START**, clicked it; engine log reached “game started”; title and menu rendered; arrow keys and Space changed the screen | Works |
| `games/nes-thwaite` | Pressed and held Enter through the title and menu; arrow keys moved the menu cursor; Enter started the game; game scene rendered; repeated three times reliably; JSNES audio worklet loaded | Works |
| `tools/egresslens` | Ran 54 probes; exit list and location shown | Works with internet |
| `tools/dns-speed-test` | Ran resolver tests; 32 of 33 resolvers answered during the test and the fastest was shown | Works with internet |
| `tools/edns-resolver-probe` | Clicked **Run 4 queries**; four resolver rows returned | Works with internet |
| `tools/webrtc-leak-detector` | Clicked **Start the test**; HTTP egress IP and WebRTC candidates shown | Works with internet |
| `tools/dns-webrtc-guide` | Opened offline; title shown; no external scripts | Works |
| `tools/sandstone` | Typed `https://example.com` and clicked **Submit**; page loaded through the public Wisp relay inside the iframe | Works with internet |
| `games/gameboy-tobu` | Embedded Tobu Tobu Girl ROM booted; Tangram and sound-credit screens ran; Enter, ArrowRight and X changed the game screen; screen reached the title scene | Works |
| `games/leaf-leap` | Pressed Space and ArrowRight; player moved, score showed 10 | Works |
| `games/sunset-sprint` | Pressed Enter; countdown and road rendered; ArrowRight changed the view | Works |
| `tools/corn-ng` | Served from a local HTTP server under `/lunamix-ultimate/tools/corn-ng/`; relay auto-probe found a working public Wisp relay; typed `example.com` and clicked Start proxy; the proxied page loaded in the iframe | Works on localhost or HTTPS with internet |
| `tools/doh-latency-test` | Clicked **Start Test**; after 8 s it showed 14 / 1220 servers tested with results and stats; clicked **Cancel** twice to confirm; test stopped and reset | Works with internet |
| `tools/site-reachability` | 11 of 11 popular-site icon checks showed healthy; the control row showed down; custom URL `example.com` showed "got a response" | Works with internet |
| `tools/webrtc-stun-check` | Clicked **Start the test**; HTTP egress IP and 2 WebRTC candidates shown | Works with internet |
| `tools/vpn-timezone-check` | Clicked **Run check**; browser time zone, IP, IP location and IP time zone shown; verdict rendered | Works with internet |
| `tools/offline-helper` | Opened with network disabled; 10 checkbox items; 0 non-file requests; all relative tool links resolve inside the collection | Works offline |

Not verified:

- Touch layouts on a real phone or tablet, and browsers other than Chrome (Firefox, Safari, Edge were not tested here).
- Audio output by listening. The NES page reports a running AudioContext and a connected worklet node in Chrome, and Doom starts its audio code, but sound was not heard in a headless run.
- Behavior behind an actual VPN or proxy. The test machine had direct internet access, so the leak tools correctly reported the local public IP.
- Long-term availability of third-party endpoints, resolvers, STUN servers and the public Wisp relays used by Sandstone and CornNG. For CornNG, several built-in relays failed during testing (DNS errors, 521/301/200 responses) and the auto-probe still found a working relay. Relay order and availability change over time.
- A custom Wisp or Bare relay in CornNG, and CornNG behind an HTTPS static host (only localhost HTTP was tested here).
- Game Boy audio by listening (the emulator ran and rendered; sound was not heard in a headless run).
- `tools/site-reachability` icon checks when a site's `favicon.ico` is blocked by DNS or a firewall (the control row tests the down state).

Expected console noise: `tools/egresslens` and `tools/dns-speed-test` probe many third-party servers. Some servers do not send CORS headers or do not resolve on IPv6, so Chrome logs CORS/network errors for those probes even though the apps handle them. Both bundles skip their own root-relative server checks (`/_ms/...`, `/cdn-cgi/trace`, `/tokyo.json`) when opened via `file://`, because no web server exists there.

## Games

| Folder | What it is | Author / credit | License | Source repo |
| --- | --- | --- | --- | --- |
| `games/doom/` | Doom engine running **Freedoom: Phase 1** in WebAssembly. Embedded `websockets-doom.js`, `websockets-doom.wasm`, `freedoom1.wad` and `default.cfg`. | Launcher by danborden1 (doom-web); engine from Chocolate Doom via `cloudflare/doom-wasm` and `Saketh-Chandra/doom-wasm-pwa`; Freedoom data by the Freedoom project | Engine: GPL-2.0; Freedoom data: BSD-3-Clause | https://github.com/danborden1/doom-web |
| `games/2048/` | The original 2048 sliding-tile game. | Gabriele Cirulli | MIT | https://github.com/gabrielecirulli/2048 |
| `games/tetris/` | Falling-block puzzle with hold, next, ghost piece, scoring and touch controls. | adambaialiev | MIT | https://github.com/adambaialiev/tetris |
| `games/chess/` | Mitchell D Chess: 65-level engine, lessons, clocks, hints, PGN/FEN tools and two-player mode. | Mitchell D. McPhetridge | MIT | https://github.com/mitchell-d00/Mitchell-D-Chess- |
| `games/snake/` | Canvas snake game. | HTML5 Games Studio (bytenimble/free-html5-games) | MIT | https://github.com/bytenimble/free-html5-games |
| `games/pacman/` | Arcade maze chase with ghosts, power pellets and levels. | Prateek (90s Games) | MIT | https://github.com/prateek121/90s-games |
| `games/asteroids/` | Rotate, thrust, shoot and use hyperspace. | Prateek (90s Games) | MIT | https://github.com/prateek121/90s-games |
| `games/frogger/` | Cross traffic and a river to reach the safe zone. | Prateek (90s Games) | MIT | https://github.com/prateek121/90s-games |
| `games/space-invaders/` | Defend against descending waves of invaders. | Prateek (90s Games) | MIT | https://github.com/prateek121/90s-games |
| `games/minesweeper/` | Mine-clearing puzzle with three board sizes. | Prateek (90s Games) | MIT | https://github.com/prateek121/90s-games |
| `games/breakout/` | Paddle-and-brick arcade game with power-ups. | Prateek (90s Games) | MIT | https://github.com/prateek121/90s-games |
| `games/nes-thwaite/` | Homebrew NES missile-defense game **Thwaite** v0.04 running on the JSNES emulator. ROM and emulator are packed into one page. | Game: Damian Yerrick and contributors; emulator: Ben Firshman and JSNES contributors | Game: GPL-3.0-or-later; JSNES: Apache-2.0 | https://github.com/pinobatch/thwaite-nes and https://github.com/bfirsh/jsnes |
| `games/gameboy-tobu/` | Homebrew Game Boy platformer **Tobu Tobu Girl** running on the GameBoy-Online emulator. Emulator scripts, CSS, images and ROM are packed into one page. | Game: Tangram Games; emulator: Grant Galitz | Game code: MIT; game assets: CC BY 4.0; emulator: MIT | https://github.com/SimonLarsen/tobutobugirl and https://github.com/taisel/GameBoy-Online |
| `games/leaf-leap/` | Canvas platformer: jump gaps, stomp beetles, collect sunstones. | HTML5 Games Studio | MIT | https://github.com/bytenimble/free-html5-games |
| `games/sunset-sprint/` | Canvas car racing game: three laps against traffic. | HTML5 Games Studio | MIT | https://github.com/bytenimble/free-html5-games |

## Tools

| Folder | What it is | Author / credit | License | Source repo |
| --- | --- | --- | --- | --- |
| `tools/egresslens/` | IP leak test: asks 54 places which IP they see, across IPv4, IPv6, WebRTC, regional and AI services, and groups every exit. | yt1988 | MIT | https://github.com/yt1988/egresslens |
| `tools/dns-speed-test/` | DNS speed test: measures DoH response times for 33 resolvers and estimates UDP/DoT latency. | yt1988 | MIT | https://github.com/yt1988/dns-test |
| `tools/edns-resolver-probe/` | Runs four single-use DNS queries and shows which resolver answered plus any EDNS Client Subnet. | Eric Gerard | MIT | https://github.com/ricco020/edns-resolver-probe |
| `tools/webrtc-leak-detector/` | Compares the HTTP egress IP with WebRTC candidates to detect a real-IP leak. | AnonymFlow | MIT | https://github.com/ricco020/webrtc-leak-detector |
| `tools/dns-webrtc-guide/` | Step-by-step guide to test for DNS/WebRTC leaks, enable DNS-over-HTTPS and fix WebRTC leaks. | PC Privacy Tools | MIT | https://github.com/privacy-tools-web/dns-webrtc-guide |
| `tools/sandstone/` | Browser web proxy built on Wisp, loading proxied pages inside an iframe. Official single-file release v0.2.0. | ading2210 | AGPL-3.0-only | https://github.com/ading2210/sandstone |
| `tools/corn-ng/` | Ultraviolet browser proxy with relay auto-probe and a built-in list of public Wisp relays. Static multi-file app. Needs HTTPS or localhost for its service worker. | CornNG contributors; Ultraviolet, BareMux and libcurl contributors | AGPL-3.0 | https://github.com/corn-unblocked/cornng-frontend |
| `tools/doh-latency-test/` | Times a long built-in list of public DoH resolvers, checks DNS resolution and sorts results by latency. | Viktor45 | GPL-3.0 | https://github.com/viktor45/race |
| `tools/site-reachability/` | Icon reachability checks for 11 popular sites plus a control row, and a custom URL test with a "not proof" warning. | Robert Alexander (robalexdev) | MIT | https://github.com/robalexdev/host-reachability-check |
| `tools/webrtc-stun-check/` | Second WebRTC leak page: compares HTTP exit IP with published STUN/WebRTC candidates. | AnonymFlow | MIT | https://github.com/ricco020/webrtc-leak-detector |
| `tools/vpn-timezone-check/` | Compares browser time zone with the public IP time zone. A heuristic, not proof. | Richard Antal Nagy (dubniczky); adapted by Lunamix | MIT | https://github.com/dubniczky/VPN-Detect |
| `tools/offline-helper/` | Original offline guide: test order, leak meanings, limits (DoT, TLS/ECH), safe proxy switching and a checklist. No network requests. | Lunamix (original work) | MIT | none (original) |

## Modifications and bundling notes

- **`games/doom/`** — The engine WASM, loader, `default.cfg` and Freedoom WAD are stored as gzip + base64 blocks inside the HTML. The page decodes and decompresses them with `DecompressionStream`, passes the WASM bytes to Emscripten, and writes the WAD/config into the in-memory filesystem. No network request is made for game data or engine. `-nomusic` is kept from the upstream launcher. See `games/doom/NOTICE.md` and its license files.
- **`games/nes-thwaite/`** — The JSNES 3.1.0 browser bundle and the unmodified Thwaite v0.04 ROM are inlined in a new page wrapper. Two audio-related changes keep `file://` play reliable: JSNES now reads its worklet source via a `FileReader` `data:` URL instead of a `blob:` URL (Chrome refuses `blob:` worklets from `file://` pages), and the page wrapper disables JSNES's audio-underrun catch-up frames so emulation stays paced by `requestAnimationFrame` instead of running in bursts. Game emulation logic is unchanged. See `games/nes-thwaite/NOTICE.md`.
- **`games/2048/`** — CSS, three Clear Sans WOFF fonts and the JavaScript files are inlined. Links to icon images were removed. Game logic is unchanged. See `games/2048/NOTICE.md`.
- **`tools/egresslens/`** — CSS, fonts, logos, English UI strings and the share module are inlined. The language-folder redirect is disabled (English only). Decorative country flags are omitted. Root-relative links go to the live site; the home link points to this landing page. A small guard rejects root-absolute `fetch()` calls when opened via `file://`. See `NOTICE.md` in that folder.
- **`tools/dns-speed-test/`** — CSS, fonts, logos, English UI, resolver icons and the share module are inlined. The language redirect is disabled (English only). A small guard rejects root-absolute `fetch()` calls when opened via `file://`. See `NOTICE.md` in that folder.
- **`tools/dns-webrtc-guide/`** — The upstream page's Umami analytics tag was removed, along with `@font-face` rules that pointed to font files not present in the repository. Internal links point to this collection or the public site, and a `<title>` was added. See `NOTICE.md` in that folder.
- **`tools/sandstone/`** — `index.html` is the unmodified `sandstone.html` asset from release v0.2.0. No changes.
- **`games/gameboy-tobu/`** — `index.xhtml` and the 11 upstream scripts are combined into one HTML page. The CSS and its six SVG background images are inlined (images as data URIs). The `window.onload` handler also loads the embedded ROM (base64, 262,144 bytes, SHA-1 `8a8f3c1f21f903ea5a7df8fc8b0a6aa5a602e150`). Emulator and ROM code are unchanged. See `games/gameboy-tobu/NOTICE.md`.
- **`tools/doh-latency-test/`** — One HTML file: CSS, theme script, app script and the 1,220-line `servers.txt` list are inlined. Google Fonts is replaced by an embedded 9-icon subset of Material Symbols (Apache-2.0). The CSP meta tag and PWA service worker are removed because the single file has no `sw.js` or icon files. The About text now states that DNS queries go to the servers in the list, and the install step text is updated. See `NOTICE.md`.
- **`tools/site-reachability/`** — The upstream script is inlined. The GoatCounter analytics tag is removed. The external `monitor.json` list is replaced by an inline curated list (11 popular sites plus one control that must fail). The 217 KB external Bulma CSS is replaced by small inline CSS covering the used classes. A custom URL test is added with a clear "not proof" note. See `NOTICE.md`.
- **`tools/vpn-timezone-check/`** — New page using the upstream comparison idea. The original calls `ipgeolocation.io` with an API key; this copy uses the keyless `ipwho.is` endpoint instead, shows offsets and location, and adds a strong heuristic warning. See `NOTICE.md`.
- **`tools/corn-ng/`** — Unmodified copy of the upstream `dist/` build output. See `NOTICE.md` for relay and AGPL notes.
- **`tools/webrtc-stun-check/`** — Unmodified copy of the upstream single HTML page. It has a different folder name from the existing same-repo `webrtc-leak-detector/` page. See `NOTICE.md`.
- **`games/leaf-leap/`**, **`games/sunset-sprint/`** — Copied as published single-file pages, no changes.
- **`tools/offline-helper/`** — New original page written for this collection, with its own MIT license. No third-party code and no network requests.
- **`tools/edns-resolver-probe/`**, **`tools/webrtc-leak-detector/`** — Copied as published, no changes.
- **`games/tetris/`**, **`games/chess/`**, **`games/snake/`**, and the six **90s-games** titles — Copied as published single-file pages, no changes.
- **`index.html`** (this collection's landing page) and **`README.md`** are new and written for this collection.

## Network and privacy

- The collection adds no analytics, telemetry or trackers.
- Games make no network requests.
- `tools/egresslens/` contacts many public endpoints and IP-echo services from your browser. Some requests are cross-origin probes that the app expects to fail.
- `tools/dns-speed-test/` sends DNS-over-HTTPS queries to public resolvers from your browser.
- `tools/edns-resolver-probe/` queries `edns.ip-api.com` and uses `ip-api.com` observations.
- `tools/webrtc-leak-detector/` fetches your public IP from `api.ipify.org` and gathers ICE candidates using public STUN servers.
- `tools/sandstone/` is a web proxy. By default it uses the public Wisp relay `wss://wisp.mercurywork.shop/`; the relay operator can see the sites you browse through it. Treat it like any public proxy. AGPL-3.0 source is at https://github.com/ading2210/sandstone.
- `tools/corn-ng/` is a web proxy. It tries a built-in list of public Wisp relays when it loads (the list is in its bundled JavaScript). Relay operators can see the sites you browse through them. It needs a service worker (HTTPS or localhost) and has a settings option for a custom Wisp or Bare relay. AGPL-3.0 source is at https://github.com/corn-unblocked/cornng-frontend.
- `tools/doh-latency-test/` sends DNS-over-HTTPS queries only to the resolver URLs in its built-in list (or a list you load). No analytics.
- `tools/site-reachability/` requests `favicon.ico` from each listed site every 60 seconds, and requests the URL you type in the custom test. No analytics.
- `tools/webrtc-stun-check/` fetches your public IP from `api.ipify.org` and gathers ICE candidates with public STUN servers (`stun.l.google.com`, `stun1.l.google.com`, `stun.cloudflare.com`). No analytics.
- `tools/vpn-timezone-check/` makes one request to `https://ipwho.is/` when you click **Run check**. No API key, no analytics.
- `tools/offline-helper/` makes no network requests.
- No credential-stealing, token-stealing or network-attacking tools are included. Sandstone and CornNG only fetch pages you request and rewrite them for display; neither has attack tooling.

## Excluded candidates

These projects were considered and left out:

- `milkycloud-dev/vpn-probe` — proprietary license; not redistributable.
- `privacy-tools-web/dns-leak-test` — its "DNS test" uses browser heuristics rather than real DNS queries, and the page includes a hidden Umami analytics tag.
- `GUST` — a single HTML file, but it includes a credential vault and Discord token tooling, needs CDN dependencies, and is 4.9 MB.
- `BrainicHQ/DoHSpeedTest` — depends on Tailwind and Chart.js from CDNs; not self-contained.
- `GMH-Code/Qwasm` — license metadata is unclear.
- OONI Probe Web — no `LICENSE` file in the repository root even though `package.json` lists BSD-3-Clause; building was not attempted.
- EmulatorJS, js-dos and Ruffle — multi-file runtime/asset bundles, not single-file HTML without extra files. JSNES and the Doom WebAssembly build cover the emulator/WASM demand here.

Batch 2 candidates considered and left out:

- `s0lace-games/phyro` — single HTML, but its CORS proxy fallbacks failed in testing (401, 403, 500 and timeouts) and the page stayed on "Loading…". Its iframe sandbox also uses `allow-scripts allow-same-origin` together, which weakens sandboxing. Not included.
- `RiptideMC/HORIZON` — contains Discord token/client tooling and "proxy/exploiting" features; excluded by the collection rules.
- `GUST` — credential/token vault tooling; excluded.
- `who-are-you` — 47 MB and 1019 files, and probes ad/tracker domains; too large and not a clean fit.
- `realdivinetech/vpn-detection-app`, `IP-Security-Analyzer`, `DNSLeakTester`, `yt1988/ip-quality-test` — need a server, Worker or API backend; not static browser checks.
- `sihuangtech/ip-purity-checker` — incomplete and dependent on an external API.
- `titaniumnetwork-dev/Ultraviolet-Static`, `Ultraviolet-Static-Archive`, `freedombrowser/Infrared` — front ends without the needed Ultraviolet transport scripts, or no license file (Archive). No second working proxy was assembled from them with a clear license; CornNG is the one working new proxy.
- `GMH-Code/Qwasm` (Quake) — repository has source only, no release, and needs game data (PAK files). The free LibreQuake lite data is about 53 MB zipped, which does not fit a single-file page. No Quake-family game is included. See Decisions.
- `onaluf/RacerJS` — needs an external jQuery 1.4 script and its art is CC BY-SA 3.0; `Sunset Sprint` is a simpler self-contained racing game.
- `blockchecker` — its static pages rely on many unreliable public CORS proxies; not included.
- `milkycloud-dev/vpn-probe` (proprietary) and `BrainicHQ/DoHSpeedTest` (CDN dependencies) remain excluded from batch 1.
- **Not found at all:** a pure-browser DNS-over-TLS (DoT) checker or TLS/ECH checker. Browser page scripts cannot open TCP port 853 or read TLS handshake/ECH details. `tools/offline-helper/` explains this gap.

## Decisions for Lunamix

1. **Keep Doom?** It works, but `games/doom/index.html` is 17.2 MB (the embedded Freedoom WAD is 28.8 MB before gzip) and needs a browser with `DecompressionStream` (current Chrome, Edge, Firefox, Safari). Decide if that size fits how you distribute the collection, or drop it.
2. **Sandstone depends on a public relay.** It is AGPL-3.0-only and uses `wss://wisp.mercurywork.shop/` by default. It worked in testing. Decide if a third-party proxy relay is acceptable, if you want to change to a self-hosted Wisp server, or if it should be removed. The file itself is unmodified.
3. **Own-site checks in EgressLens and DNS Speed Test.** When opened via `file://`, their root-relative own-site checks are skipped. If you host the collection on a web server, those checks can run; the current guard only activates on `file:`.
4. **Third-party endpoints.** The four checking tools depend on external services (IP-echo APIs, 33 DNS resolvers, STUN servers, `ip-api.com`, the Wisp relay). Decide if you accept that list. None of the tools adds analytics, and the Umami tag was removed from the guide copy.
5. **Root page link.** The new landing page is `lunamix-ultimate/index.html`; existing root files are untouched, so the root Folder Runner does not yet link to it. Linking from the root page would require an edit to the existing root file; not done without your approval.
6. **CornNG relays and hosting.** CornNG works, but only through third-party public Wisp relays, and several built-in relays failed during testing. It also needs HTTPS or localhost because of its service worker. Decide if public relays are acceptable, if you want to list only your own relay, or if it should be removed. If you host a modified copy for others, AGPL-3.0 requires you to offer its source.
7. **No second working proxy.** CornNG is the only new working proxy in batch 2. `phyro` failed, and the other Ultraviolet candidates were incomplete or had no license. Decide if one more proxy is enough or if you want a self-hosted relay setup (which needs a server).
8. **License mix.** Batch 2 adds AGPL-3.0 (`tools/corn-ng/`) and GPL-3.0 (`tools/doh-latency-test/`) items next to the existing AGPL Sandstone. Decide if that mix fits how you distribute the collection.
9. **Heuristic checks and wording.** `tools/vpn-timezone-check/` is a time-zone heuristic (not proof) and `tools/site-reachability/` uses a `no-cors` check that cannot read the status code. Both pages state their limits. Decide if you want to keep these softer checks in the collection.
10. **CornNG file layout.** `tools/corn-ng/` is a multi-file folder (about 7 MB) and is the only item that does not run from one HTML file or from `file://`. Decide if that is acceptable for the collection's "one folder, no server" rule, or if it should live in a separate section.
11. **Missing checks and Quake.** No pure-browser DoT, TLS/ECH or server-side block checker was found, and no Quake-family port is included because it needs large game data. Decide if you want server-side tools for those (which break the static-only rule) or if the gaps stay documented.
12. **Tobu Tobu Girl ROM and assets.** The game ROM and its assets are CC BY 4.0 (code MIT). Attribution is in the page footer/menus and `NOTICE.md`. Decide if you accept carrying a third-party ROM in the collection.

## Licenses

Every item folder contains the full license text from its source project. `games/doom/` has separate GPL-2.0 and Freedoom BSD-3-Clause license files. `games/nes-thwaite/` has separate GPL-3.0-or-later (game) and Apache-2.0 (JSNES) license files. `games/gameboy-tobu/` has separate MIT files for GameBoy-Online and Tobu Tobu Girl plus the CC BY 4.0 license text for the game assets. `tools/offline-helper/` is original work under the collection's MIT license. The other folders use `LICENSE.txt`. See the per-folder `NOTICE.md` files for sources, hashes and change details where files were bundled or changed. Material Symbols icons in `tools/doh-latency-test/` are Apache-2.0 (Google Material Design Icons).
