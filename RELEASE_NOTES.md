# Bangla War v2.2.0 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-01

তোমার শহর, তোমার যুদ্ধ — v2.2.0 is the graphics overhaul. Same browser FPS, no download, now with an HDR look.

## What's new
1. **HDR post-processing** — two-level bloom, depth-based SSAO, sun lens flare, ACES tonemapping + colour grade, chromatic aberration, film grain and MSAA anti-aliasing.
2. **PMREM/PBR lighting + shader sky** — environment lighting, procedural sky with sun disc and animated fbm clouds.
3. **Animated shader water** — fresnel reflection, sun glint and foam in Hatirjheel, Puran Dhaka and Cox's Bazar.
4. **Detailed world** — building facades with bump + emissive window maps, wet-road PBR reflections in rain, lamp halos, instanced grass/debris ground detail.
5. **Ultra graphics mode** — new Ultra setting beside Auto/High/Low; Auto scales by FPS and software WebGL falls back to direct rendering so the page still loads.

## Known limits
- Post effects activate on a real GPU; in the headless audit browser they were verified by source/shader review, not visually.
- Profile/leaderboard live for the session only (no account backend yet).
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
