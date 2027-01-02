<div align="center">

![Bangla War banner](assets/banner.svg)

# Bangla War — বাংলা ওয়ার

### তোমার শহর, তোমার যুদ্ধ — *Your city, your war.*

**A browser FPS set in Bangladesh. No download, no install — open the link and play.**

[![Play Now](https://img.shields.io/badge/▶_PLAY_NOW-kobitalha.github.io%2FBangla--War-0a7a3d?style=for-the-badge)](https://kobitalha.github.io/Bangla-War/)
![Version](https://img.shields.io/badge/version-v3.1.0-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Browser%20%7C%20PC%20%7C%20Mobile%20%7C%20Controller-orange?style=for-the-badge)
![Tech](https://img.shields.io/badge/Three.js-WebGL%20%2F%20WebGPU-purple?style=for-the-badge)

[🎮 Play](#-play-now) · [📸 Screenshots](#-screenshots) · [🗺 Maps](#-maps) · [🔫 Weapons](#-weapons) · [✨ Features](#-features) · [🎖 Ranked](#-ranked-system) · [🕹 Controls](#-controls) · [🚀 Releases](#-releases) · [🛠 Tech](#-tech-stack)

</div>

---

## 🎮 Play Now

👉 **https://kobitalha.github.io/Bangla-War/**

| | |
|---|---|
| **Mode** | Squad Team Deathmatch — 4 vs 5, first to 12, 3:00 matches |
| **Players** | You + squad bots, plus real peer-to-peer rooms with friends |
| **Download** | None — runs in the browser as a single page |
| **Devices** | Desktop, phone (landscape recommended) and game controller |

> **Tip:** On phone, press **Play** and the game tries fullscreen + landscape lock automatically. Low-end phone? Switch graphics to **Low** in the lobby.

---

## 📸 Screenshots

### Lobby — choose map, weapon, weather and rank
![Bangla War lobby](assets/lobby.svg)

### Gameplay — Mirpur Circle, HUD, minimap and squad bots
![Bangla War gameplay](assets/gameplay.svg)

### Ranked Ladder — Season 1 · Dhaka
![Bangla War ranked ladder](assets/ranked.svg)

---

## 🗺 Maps

Four hand-built Bangladesh locations, each with its own layout and fight style:

| Map | Setting | Highlights |
|---|---|---|
| **Mirpur Circle** (মিরপুর ১০) | Roundabout, close combat | Red BRTC double-decker, CNG, rickshaw, metro-rail pillars, foot overbridge, Bangla signboards |
| **Hatirjheel** | Bridge over the lake | Lake, arch bridge, boats, city skyline, animated shader water |
| **Puran Dhaka** | Old-town alleys | Narrow goli, tea stalls, tangled wires, launch ghat, minaret |
| **Cox's Bazar** | Sugandha Beach | Sea, palm trees, umbrellas, lifeguard tower, boats, hotels, rolling beach ball |

**Weather & time:** 🌧 **Brishti** (rain + thunder + wet-road reflections) and 🌇 **Bikel** (golden hour), with clouds, birds, dust and ambient city sound (horns, rickshaw bells).

---

## 🔫 Weapons

| Weapon | Type | Special |
|---|---|---|
| 🐅 **Royal Bengal** | Assault rifle | Tiger-stripe skin — kill effect leaves claw marks with a roar |
| ⚡ **Kalboishakhi** | Bolt sniper | Lightning skin, scope — kill effect calls a storm cloud and lightning |
| 🌸 **Shapla** | SMG | Fast close-range fire, 40-round magazine |

Plus grenades, a 3-kill-streak **airstrike**, helicopter flyby, health packs, shell casings, weapon sway and camera shake.

---

## ✨ Features

### 👥 Multiplayer & voice
- **4v5 Squad TDM** — squad bots (Rahim, Karim, Sumon) fight on your side against 5 enemy bots with names and crouch AI.
- **Real WebRTC peer-to-peer rooms** — create a room, share the code, and position / shots / chat sync with your friend. **No server needed.**
- **Voice chat** — mic on/off, mute, mic-level meter and **V** push-to-talk on PC; hear your room partner when connected.

### 💥 Physics & combat feel
- Red **explosive barrels** with chain explosions, knockable crates and a rolling beach ball — gravity and bounce on props.
- Damage numbers, hit-direction indicator, double/triple-kill banners, killfeed and minimap with squad/foe dots.

### 🏆 Profile & leaderboard
- Callsign/avatar **login**, XP and levels, live standings any time (hold **Tab** on PC).
- *Note: profile and rank currently live for the session only — no account backend yet.*

### ✨ Graphics
- **HDR post-processing** — two-level bloom, depth-based SSAO, sun lens flare, ACES tonemapping + colour grade, chromatic aberration, film grain and MSAA anti-aliasing.
- **PMREM/PBR environment lighting**, procedural shader sky (sun disc + animated clouds), animated shader water with fresnel reflection, sun glint and foam.
- Detailed building facades (bump + emissive windows), wet-road reflections, lamp halos, instanced grass/debris, contact shadows and 512px textures.
- **Ultra / Auto / High / Low** graphics modes — Auto scales quality by FPS; **WebGPU** rain/dust particle FX where supported, with automatic WebGL fallback.

### 🪖 3D models
- Camo soldier with articulated arms and helmet / NVG / radio / chest-rig kit.
- Detailed view-gun with rails, red-dot sight, sling and camo sleeves.
- Bus / CNG / rickshaw with mirrors, grille, cage, spokes and mudguards; buildings with parapets, shopfronts, rooftop dishes, solar panels and railings; branched layered trees.
- A **glTF soldier model** (`bengal-soldier.glb`, embedded) loads into every map.

### 📱 PWA
- Manifest, icon and **Install App** button — use *Add to Home Screen*. Offline play is not guaranteed on this single-file host.

---

## 🎖 Ranked System

**Season 1 · Dhaka Ranked** — a PUBG / CODM-style ladder:

```
Rookie (Bronze) → Veteran (Silver) → Elite (Gold) → Pro (Platinum)
→ Master (Diamond) → Grandmaster (Crown) → Legendary (Ace) → Conqueror
```

- Every tier has **V → IV → III → II → I** divisions; higher tiers need more Rank Points.
- Lobby **rank strip** opens the full Ranked Ladder with protection rules.
- **RP breakdown** after every match — win, kills, headshots, MVP, streak and accuracy all count; a strong performance in a loss can still gain RP.
- **Promotion banner**, **rank protection** (saves you once from demotion; 3-win streak earns a new one) and win-streak bonus.
- Rank emblems shown in the HUD, leaderboard and profile.

---

## 🕹 Controls

Full mapping: **[docs/CONTROLS.md](docs/CONTROLS.md)** — also in the in-game 🕹 Controls overlay.

### 🖥 Desktop
| Key | Action | Key | Action |
|---|---|---|---|
| **WASD** | Move | **Space** | Jump |
| **Mouse** | Look (pointer lock) | **Shift** | Sprint |
| **Click / hold** | Fire | **R** | Reload |
| **Right-click** | Aim / sniper scope | **G** | Grenade |
| **E** | Airstrike (when unlocked) | **C** | Crouch |
| **V** | Push-to-talk | **Tab** (hold) | Leaderboard |

### 🎮 Controller (Xbox-style)
Left stick move · right stick look · **RT** fire · **LT** aim · **A** jump/Play · **B** crouch · **X** reload · **Y** airstrike · **LB** grenade · **RB/L3** sprint · **Start** pause · **Back** leaderboard · **D-pad** changes map/gun in the lobby · vibration on shoot/hurt/kill.

### 📱 Phone (landscape)
Left joystick move (push fully = sprint) · drag right side to look · **FIRE / AIM / JUMP / RELOAD / NADE / CROUCH** buttons · notch-safe HUD · portrait shows a rotate prompt, with a “play in portrait anyway” option.

---

## 📱 Mobile Fix (v2.4.0) + Result Screen Fit (v2.4.1)

Phone play got a full pass after real-device playtesting — desktop is unchanged:

- 🎚 **Sensitivity** — touch look defaults to 135% with a lobby slider, so aiming no longer feels slow
- 🎯 **Aim assist** — gentle snap/slowdown near enemies on touch
- 🕹 **Floating joystick** — movement starts where your thumb lands; bigger FIRE/AIM buttons
- 🧭 **Gyro aim** — optional toggle (off by default)
- 🏅 **Rank-up card** — small top-corner card that never covers the Next / Quit buttons (mobile + desktop)
- 📜 **Result & pause screens** — scrollable, with action buttons fixed and always reachable
- ⚡ **Auto smooth mode** — graphics step down automatically when frame rate drops
- 🤖 Slightly fairer bots on touch devices, clearer hit markers and damage numbers
- 📋 **Result screen fit (v2.4.1)** — compact rank card with inline RP breakdown, compact stats, top-5 standings, two-column landscape (rank+stats left, standings right), Next Match / Quit to Lobby fixed footer always visible with no scroll; desktop compact too

## 🚀 Releases

| Version | Date | Highlights |
|---|---|---|
| **v3.1.0** | 2027-01-03 | 🎭 Phase A+B — Blender character refine + animation (idle/walk/run/reload/ability/death/emote), graphics enhance, gameplay polish (plant/defuse, buy, weapon drop, armor, utility, killcam, MVP) |
| **v3.0.1** | 2027-01-02 | 🛠 Playtest bugfix + optimization — enemy AI unstuck, chess-pawn model fix, graphics enhanced, draw calls ~3,376 → ~1,100 |
| v3.0.0 | 2027-01-02 | 🏛 Live-service update — professional lobby, 6 Blender characters + abilities, Ballot Box plant/defuse, buy economy, pass/clan/shop |
| **v2.4.1** | 2027-01-02 | 📋 Result screen fit — compact rank card, top-5 standings, two-column landscape, fixed footer buttons |
| **v2.4.0** | 2027-01-02 | 📱 Mobile fix — sensitivity slider, aim assist, floating joystick, gyro, rank-up card bug |
| **v2.3.1** | 2027-01-01 | 🐛 Playtest bugfix — rematch freeze, GPU leaks, touch/pointer-lock, spawn protection |
| **v2.3.0** | 2027-01-01 | 🎖 Ranked system (Season 1 Dhaka, Rookie → Conqueror) + 3D model upgrade |
| **v2.2.0** | 2027-01-01 | ✨ Graphics overhaul — HDR bloom/SSAO, shader sky & water, Ultra mode |
| **v2.1.0** | 2027-01-01 | 🖥🎮📱 Desktop, controller & mobile-landscape controls |
| **v2.0.0** | 2027-01-01 | 👥 Squad multiplayer, WebRTC rooms, voice chat, physics, Cox's Bazar, leaderboard, WebGPU, glTF, PWA |
| **v1.1.0** | 2027-01-01 | Renamed to **Bangla War**; Puran Dhaka, Shapla SMG, weather, grenade/crouch |
| **v1.0.0** | 2027-01-01 | First release as *Dhaka Strike* — Mirpur Circle & Hatirjheel, Royal Bengal & Kalboishakhi |

Full details: **[CHANGELOG.md](CHANGELOG.md)** · Latest release: **[RELEASE_NOTES.md](RELEASE_NOTES.md)**

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Rendering | [Three.js](https://threejs.org/) — WebGL, with WebGPU particle FX where supported |
| Language | HTML / CSS / JavaScript — single-file build, no build step |
| Multiplayer & voice | WebRTC peer-to-peer (no game server) |
| Controller | Gamepad API with vibration |
| Models | Procedural 3D + embedded glTF (`bengal-soldier.glb`) |
| Hosting | GitHub Pages |

The whole game ships as one `index.html` (~1.5 MB). Clone the repo and open `index.html`, or just play the live link above.

---

## ⚠️ Known Limits

- Rank Points and profile live for the session only (no account backend yet).
- Post effects activate on a real GPU; software/headless WebGL falls back to direct rendering.
- WebGPU FX need a supporting browser/device; others get the WebGL fallback.
- PWA offline service worker cannot be served from this single-file host.
- Orientation lock depends on the browser — iOS has no lock, so the rotate prompt guides you there.

---

<div align="center">

**Made by [KobiTalha](https://github.com/KobiTalha)** · তোমার শহর, তোমার যুদ্ধ 🇧🇩

⭐ Star the repo if you enjoyed it — and share the room code with a friend!

</div>
