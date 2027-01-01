# Bangla War — বাংলা ওয়ার

**তোমার শহর, তোমার যুদ্ধ** — a browser FPS set in Bangladesh. No download: open the page and play.

🎮 **Play:** https://kobitalha.github.io/Bangla-War/

## Maps
- **Mirpur Circle** — roundabout, red BRTC double-decker, CNG, rickshaw, metro rail, foot overbridge, Bangla signboards
- **Hatirjheel** — bridge, lake, arch, boat, skyline
- **Puran Dhaka** — narrow alleys, tea stalls, launch ghat, minaret
- **Cox's Bazar** — Sugandha Beach, sea, palm trees, umbrellas, lifeguard tower, boats, hotels

## Weapons
- 🐅 **Royal Bengal** — assault rifle, tiger-stripe skin, claw-mark kill effect
- ⚡ **Kalboishakhi** — bolt sniper with scope, lightning kill effect
- 🌸 **Shapla** — SMG

## Features
- 🏅 **Ranked system (v2.3.0)** — Season 1 Dhaka Ranked, PUBG/CODM-style tiers Rookie (Bronze) → Veteran (Silver) → Elite (Gold) → Pro (Platinum) → Master (Diamond) → Grandmaster (Crown) → Legendary (Ace) → Conqueror, each with V→I divisions, Rank Points, lobby rank strip + full ladder, end-of-match RP breakdown, promotion banner, rank protection and win-streak bonus
- 🪖 **3D model upgrade (v2.3.0)** — camo soldier with articulated arms and helmet/NVG/radio/chest-rig kit, detailed view-gun (rails, red-dot, sling, camo sleeves), richer bus/CNG/rickshaw/buildings/trees, contact shadows, 512px textures, crisper shadows, sky haze and sharpening
- ✨ **Graphics overhaul (v2.2.0)** — HDR post-processing: two-level bloom, SSAO, sun lens flare, ACES tonemapping + colour grade, chromatic aberration, film grain, MSAA; PMREM/PBR environment lighting, procedural shader sky, animated shader water, detailed building facades, wet-road reflections, instanced ground detail, and a new **Ultra** graphics mode (Auto scales by FPS)
- 🎮 **Three-way controls (v2.1.0)** — Desktop (WASD + mouse, pointer lock), game controller (sticks, triggers, vibration), and mobile landscape (fullscreen + landscape lock, rotate prompt in portrait)
- 👥 **Multiplayer** — 4v5 Squad Team Deathmatch with squad bots, plus real WebRTC peer-to-peer rooms: create a room, share the code, and position/shots/chat sync with your friend — no server needed
- 🎙 **Voice chat** — mic on/off, mute, **V** push-to-talk, mic level meter
- 💥 **Physics** — explosive barrels with chain explosions, knockable crates, rolling beach ball, gravity and bounce
- 🏆 **Leaderboard + login** — callsign/avatar profile, XP and levels, live standings (hold **Tab**)
- ⚡ **WebGPU** particle FX (rain/dust) where supported, with automatic WebGL fallback
- 🪖 **glTF soldier model** loaded into every map
- 📱 **PWA** — manifest, icon and Install App button (Add to Home Screen)
- Minimap, killfeed, damage numbers, hit-direction indicator
- 3-kill streak airstrike, helicopter flyby, grenade, crouch, health packs
- Weather: Brishti (rain + thunder) and Bikel (golden hour)
- Ambient city sound, Auto/Ultra/High/Low graphics, FPS meter, fullscreen

## Controls
See [docs/CONTROLS.md](docs/CONTROLS.md). PC: WASD + mouse. Controller: sticks + RT/LT. Phone: landscape joystick + drag look + FIRE/AIM/JUMP/RELOAD buttons.

## Tech
Single-file build: HTML/CSS/JavaScript + [Three.js](https://threejs.org/) (WebGL/WebGPU), WebRTC for peer-to-peer multiplayer and voice, Gamepad API for controllers. The whole game ships as `index.html` — no build step, hosted on GitHub Pages.

## Release notes
See [CHANGELOG.md](CHANGELOG.md) and [RELEASE_NOTES.md](RELEASE_NOTES.md) — latest: **v2.3.0**.

Made by [KobiTalha](https://github.com/KobiTalha).
