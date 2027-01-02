# Bangla War v3.0.1 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-02

তোমার শহর, তোমার যুদ্ধ — v3.0.1 is the Playtest Bugfix + Optimization update. We played it ourselves, found the bugs, and fixed them: enemies no longer get stuck at base, characters no longer look like chess pawns, graphics glitches are cleaned up, and draw calls dropped from ~3,376 to ~1,100 for best optimization on phone and PC.

## What's fixed
1. **Enemy AI** — bots leave base, move, aim, shoot, plant/defuse.
2. **Character models** — scale/orientation/animation corrected.
3. **Graphics** — enhanced and de-glitched; no more buggy look.
4. **Optimization** — ~3,376 → ~1,100 draw calls, smoother FPS.
5. All v3.0.0 content kept: professional lobby, 6 characters with abilities/ultimates/outfits, Competitive Ballot Box 5v5 plant/defuse, buy economy, Battle Pass, clan, leaderboard, skin shop, ranked Season 1, mobile fixes.

## Known limits
- Progression (Rank Points, pass, clan, coins, profile) lives for the session only — no account backend yet.
- Characters are stylized v1 Blender models; hand-refinement is ongoing.
- Post effects activate on a real GPU; software WebGL falls back to direct rendering.
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.
- Gyro needs device-motion permission where the browser asks for it.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
