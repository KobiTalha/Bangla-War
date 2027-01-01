# Bangla War v2.3.1 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-01

তোমার শহর, তোমার যুদ্ধ — v2.3.1 is a playtest bugfix release. The game was played end-to-end (lobby → match → pause → rematch), bugs were found and fixed. No new content; everything from v2.3.0 (ranked system, 3D models, HDR graphics) is still here, just smoother.

## What's fixed
1. **Rematch freeze** — Play used to rebuild the whole map and freeze; same-map rematch now only resets props/health/bots, and GPU memory leaks between matches are closed.
2. **Touch & mouse** — multi-touch no longer yanks the camera, and click-to-lock no longer fires a shot.
3. **Pause behaviour** — Esc (leaving pointer lock) auto-pauses; bots no longer shoot behind the portrait rotate prompt.
4. **Fair fights** — bots re-check line of sight per shot (no through-wall burst hits), and you get 1s spawn protection.
5. **Stability** — low-FPS phones no longer run in slow-motion, stale airstrike/reload timers can't leak into the next match, and Enter on a focused Play button can't restart a match.

## Known limits
- Rank Points and profile live for the session only (no account backend yet).
- Post effects activate on a real GPU; headless/software WebGL falls back to direct rendering.
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
