# Bangla War v2.3.0 — Release Notes

**Play now:** https://kobitalha.github.io/Bangla-War/
**Date:** 2027-01-01

তোমার শহর, তোমার যুদ্ধ — v2.3.0 brings a proper ranked ladder and a big 3D modelling upgrade. Same browser FPS, no download.

## What's new
1. **Season 1 Dhaka Ranked** — PUBG/CODM-style tiers: Rookie (Bronze) → Veteran (Silver) → Elite (Gold) → Pro (Platinum) → Master (Diamond) → Grandmaster (Crown) → Legendary (Ace) → Conqueror, each tier split into V→I divisions.
2. **Rank Points & ladder** — lobby rank strip, full Ranked Ladder overlay, end-of-match RP breakdown (win/kills/headshots/MVP/streak/accuracy), promotion banner, rank protection and win-streak bonus. Rank emblems appear in the HUD, leaderboard and profile.
3. **Soldier & view-gun models** — camo soldier with articulated arms and helmet/NVG/radio/chest-rig kit; detailed view-gun with rails, red-dot, sling and camo sleeves.
4. **World model detail** — bus/CNG/rickshaw mirrors, grille, cage, spokes, mudguards; building parapets/shopfronts/rooftop dishes, solar panels and railings; branched layered trees, detailed wheels and contact shadows.
5. **Graphics polish** — 512px textures, camera-tracking crisp shadows, sky haze + sun halo, aerial-perspective fog and sharpening over the existing HDR bloom/SSAO/PBR pipeline.

## Known limits
- Rank Points and profile live for the session only (no account backend yet).
- Post effects activate on a real GPU; headless/software WebGL falls back to direct rendering.
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.
- Orientation lock depends on the browser; iOS has no lock, so the rotate prompt guides you there.

Full history: [CHANGELOG.md](CHANGELOG.md) · Controls: [docs/CONTROLS.md](docs/CONTROLS.md)
