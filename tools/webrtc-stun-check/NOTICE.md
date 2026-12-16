# WebRTC STUN Check: source and license notice

This folder contains an unmodified copy of a single-file WebRTC leak detector.

- Title: WebRTC Leak Detector
- Author: AnonymFlow (ricco020)
- Source: https://github.com/ricco020/webrtc-leak-detector
- License: MIT, Copyright (c) 2026 AnonymFlow. Full text in `LICENSE.txt`.

## Why it has a different folder name

The collection already has `tools/webrtc-leak-detector/`, which comes from the same author and repository. This second folder keeps the original page under a different name so both can be listed side by side. `index.html` is byte-for-byte the same page as upstream.

## What it does

The page creates an `RTCPeerConnection` with public STUN servers (`stun.l.google.com`, `stun1.l.google.com`, `stun.cloudflare.com`), gathers ICE candidates and shows the IP addresses they contain. It fetches your public HTTP IP from `api.ipify.org` and compares it with the WebRTC addresses. Some text links point to the author's site (`anonymflow.com`), but the page loads no scripts or images from that site and has no analytics.
