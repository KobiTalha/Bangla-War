# Bangla War v2.0.0 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-01

তোমার শহর, তোমার যুদ্ধ — v2.0.0 brings squad play, voice, physics and a beach to Bangla War.

## What's new
1. **Multiplayer** — 4v5 Squad TDM with squad bots on your side, plus WebRTC peer-to-peer rooms (share a code, no server) with position/shots/chat sync.
2. **Voice chat** — mic toggle, mute, V push-to-talk, mic level meter.
3. **Physics** — explosive barrels with chain explosions, knockable crates, rolling beach ball.
4. **Cox's Bazar map** — Sugandha Beach: sea, palms, umbrellas, lifeguard tower, boats, hotels. Now 4 maps total.
5. **Leaderboard + login** — callsign/avatar, XP/levels, live standings on Tab.
6. **WebGPU FX** — GPU rain/dust particles where supported, WebGL fallback otherwise.
7. **glTF soldier model** in every map.
8. **PWA install** — manifest + Install App button (Add to Home Screen; offline not guaranteed on this host).

## Known limits
- Profile/leaderboard live for the session only (no account backend yet).
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
