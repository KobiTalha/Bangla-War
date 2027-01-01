# Bangla War v2.4.1 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-02

তোমার শহর, তোমার যুদ্ধ — v2.4.1 is the Result Screen Fit release. After the v2.4.0 mobile fix, a real-phone playtest showed the end-of-match result screen still overflowed phone landscape: the big rank card and standings list pushed Next Match / Quit to Lobby off-screen. Root cause was percentage max-height overflow. This release makes the result screen fit properly.

## What's fixed
1. **Fits phone landscape** — the whole result screen fits a phone in landscape with no scrolling.
2. **Compact rank card** — promotion and RP breakdown inline in one tight card.
3. **Compact stats + top-5 standings** — slim stats row and only the top 5 players listed.
4. **Two-column landscape layout** — rank + stats on the left, standings on the right.
5. **Fixed footer** — Next Match / Quit to Lobby always visible and reachable.
6. **Desktop compact too** — the same tighter result screen on Windows.

## Known limits
- Rank Points and profile live for the session only (no account backend yet).
- Post effects activate on a real GPU; headless/software WebGL falls back to direct rendering.
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.
- Gyro needs device-motion permission where the browser asks for it.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
