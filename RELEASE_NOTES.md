# Bangla War v2.4.0 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-02

তোমার শহর, তোমার যুদ্ধ — v2.4.0 is the Mobile Fix release. Playtesting showed Windows was smooth but phone play was hard: sensitivity felt low, aiming was a fight, and the rank-up message covered the Next / Quit buttons. This release fixes mobile properly. No new maps or guns; desktop is unchanged.

## What's fixed
1. **Rank-up card** — the promotion message is now a small top-corner card and never covers the Next / Exit / Quit to Lobby buttons, on mobile landscape or desktop.
2. **Result & pause screens** — scrollable on mobile landscape, with action buttons fixed and always reachable.
3. **Sensitivity** — touch look defaults to 135% and there is a sensitivity slider in the lobby.
4. **Aim assist** — gentle snap/slowdown near enemies, bigger FIRE/AIM buttons, and a floating joystick that starts where your thumb lands.
5. **Gyro aim** — optional toggle, off by default.
6. **Smoothness** — auto graphics step-down on frame drops, compact landscape HUD, clearer hit markers/damage numbers, slightly fairer bots on touch.

## Known limits
- Rank Points and profile live for the session only (no account backend yet).
- Post effects activate on a real GPU; headless/software WebGL falls back to direct rendering.
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.
- Gyro needs device-motion permission where the browser asks for it.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
