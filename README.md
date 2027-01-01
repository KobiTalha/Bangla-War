# Bangla War — বাংলা ওয়ার

**তোমার শহর, তোমার যুদ্ধ** — a browser FPS set in Dhaka, Bangladesh. No download: open the page and play.

🎮 **Play:** https://kobitalha.github.io/Bangla/

## Maps
- **Mirpur Circle** — roundabout, red BRTC double-decker, CNG, rickshaw, metro rail, foot overbridge, Bangla signboards
- **Hatirjheel** — bridge, lake, arch, boat, skyline
- **Puran Dhaka** — narrow alleys, tea stalls, launch ghat, minaret

## Weapons
- 🐅 **Royal Bengal** — assault rifle, tiger-stripe skin, claw-mark kill effect
- ⚡ **Kalboishakhi** — bolt sniper with scope, lightning kill effect
- 🌸 **Shapla** — SMG

## Features
- Team Deathmatch vs 5 bots, first to 12
- Minimap, killfeed, damage numbers, hit-direction indicator
- Ranks: Goli Rookie → Para Fighter → Zila Elite → Bengal Tiger → Legendary
- 3-kill streak airstrike, helicopter flyby, grenade, crouch, health packs
- Weather: Brishti (rain + thunder) and Bikel (golden hour)
- Ambient city sound, Auto/High/Low graphics, FPS meter, fullscreen

## Controls
See [docs/CONTROLS.md](docs/CONTROLS.md). PC: WASD + mouse. Phone: joystick + drag look + FIRE/AIM/JUMP/RELOAD buttons.

## Tech
Single-file build: HTML/CSS/JavaScript + [Three.js](https://threejs.org/) (WebGL). The whole game ships as `index.html` — no build step.

## Roadmap ideas
Multiplayer (WebSocket), physics (Rapier), WebGPU renderer, Rust/WASM core, Node backend for accounts/leaderboards.

Made by [KobiTalha](https://github.com/KobiTalha).
