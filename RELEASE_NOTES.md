# Bangla War v2.1.0 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-01

তোমার শহর, তোমার যুদ্ধ — v2.1.0 makes Bangla War play properly on desktop, controller and phone. No more portrait-mode para.

## What's new
1. **Desktop controls** — WASD + mouse, pointer lock starts on Play, touch buttons stay hidden.
2. **Controller support** — left stick move, right stick look, RT fire, LT aim, A jump/Play, B crouch, X reload, Y airstrike, LB grenade, RB/L3 sprint, Start pause, Back leaderboard, D-pad map/gun in lobby, vibration on shoot/hurt/kill.
3. **Mobile landscape mode** — Play tries fullscreen + landscape lock, compact landscape lobby, notch-safe HUD, full joystick push = sprint.
4. **Portrait rotate prompt** — a clear rotate-to-landscape prompt, with an option to keep playing in portrait anyway.
5. **Lobby status chips** — Desktop / Controller / Mobile status, Landscape button, and a Controls overlay with all three mappings.

## Known limits
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.
- Controller and landscape layouts were verified with a simulated Xbox controller and touch-layout tests; real-device feel may vary.
- Profile/leaderboard live for the session only (no account backend yet).
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
