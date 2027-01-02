# Changelog

## v3.1.0 — Phase A+B: Blender Characters, Animation, Graphics & Gameplay (2027-01-03)

Beat-the-rivals update: characters, animation and presentation pushed past the competition, with gameplay polish across the competitive mode.

- 🎭 **Blender character refine** — proportion, face, hair, cloth-fold and outfit detail upgraded for all 6 heroes (Bengal Tiger, Rickshawala, Chacha, Apa, Netri, Don)
- 🏃 **Character animation** — idle, walk, run, reload, ability cast, death and victory emote animations
- ✨ **Graphics enhance** — lighting, shadows, muzzle flash, bullet tracers, hit sparks, explosions, fog/sky/water polish
- 🎯 **Gameplay polish** — plant/defuse flow, buy menu, weapon drop/pickup, armor, utility, killcam and MVP screen
- 🖱 **ADS fire kept** — right-button aim + left-click fire from v3.0.3 retained
- ⚡ **Best optimization kept** — smooth FPS on phone and PC, all modes/maps/ranked/mobile fixes retained

### Notes
- Progression (RP, pass, clan, coins) is session-only — account backend is Phase D (planned: Cloudflare Workers + D1 + Durable Objects + R2)
- Real-phone feel still needs playtest confirmation per device

## v3.0.3 — ADS Fire Fix (2027-01-03)

- 🎯 **ADS fire fix** — right mouse button diye aim kore left-click guli ekhon kaj kore; aim dhore rekheo, chere dileo fire hoy
- 🖱 **Pointer-lock fix** — ADS held thakle left click sudhu mouse re-lock kore na, shot-o fire kore; buttons bitmask diye ADS state sync


## v3.0.2 — Playtest Fix (2027-01-02)

Self-playtest fixes after v3.0.1.

- 🧍 **Lobby hero full character** — hero now framed full-body in the lobby
- 🔫 **Weapon viewmodel** — shrunk and glow reduced
- ⚽ **Spawn ball** — physics ball moved away from spawn
- 📱 **Portrait HUD** — overlap fixed on portrait phones
- 🏷 **Version label** — lobby shows v3.0.2
- 💬 **Toast clear** — stale toasts cleared when returning to lobby

## v3.0.1 — Playtest Bugfix + Optimization (2027-01-02)

Self-playtest found enemies stuck at base, chess-pawn-looking character models and broken/glitchy graphics — all fixed and optimized.

- 🤖 **Enemy AI unstuck** — bots now leave base, move, aim, shoot and play plant/defuse properly
- ♟ **Chess-pawn fix** — character model scale/orientation/animation corrected; heroes and bots read as proper fighters
- ✨ **Graphics enhanced** — glitches cleaned up, visuals polished so the game no longer looks buggy
- ⚡ **Best optimization** — draw calls cut from ~3,376 to ~1,100 for smoother FPS on phone and PC
- 📱 All v3.0.0 features kept: lobby, 6 characters, Ballot Box competitive, buy economy, pass/clan/shop, ranked, mobile fixes

### Notes
- Progression (RP, pass, clan, coins) is session-only — no account backend yet
- Real-phone feel still needs playtest confirmation per device

## v3.0.0 — Live-Service Update (2027-01-02)

Bangla War goes live-service: professional lobby, Blender characters, competitive plant/defuse and a full retention loop.

- 🏛 **Professional lobby** — 3D character lobby, red/gold theme, Bangla-first UI, profile/level/coin top bar, daily reward, missions, wheel
- 🧑‍🤝‍🧑 **6 Blender characters** — Bengal Tiger, Rickshawala, Chacha, Apa, Netri, Don (GLB models in `assets/characters/`), passive + active ability + ultimate (Q/E/X), outfit select
- 🎯 **Competitive Ballot Box** — 5v5 plant/defuse, A/B sites, first to 7
- 💰 **Buy economy** — B-key buy menu: pistol/SMG/rifle/sniper/shotgun/armor/flash/smoke, taka economy, win/loss bonuses, surrender vote
- 🎟 **Battle Pass + missions** — free pass track, daily/weekly missions
- 🛡 **Clan, leaderboard, skin shop** — clan UI, standings, weapon skin locker/shop
- ⚙️ **Polish** — HUD editor, FOV slider, separate sensitivity, loading %, Bangla/English toggle
- 📱 Existing maps, guns, ranked Season 1 and v2.4.1 mobile fixes kept

### Notes
- Progression (RP, pass, clan, coins) is session-only — no account backend yet
- Characters are stylized v1 Blender models; refinement ongoing

## v2.4.1 — Result Screen Fit (2027-01-02)

Real-phone playtest showed the result screen still overflowed phone landscape — the rank card and standings pushed the buttons off-screen. Root cause was percentage max-height overflow; fixed properly.

- 📱 **Fits phone landscape** — the whole result screen now fits without scrolling on a phone in landscape
- 🏅 **Compact rank card** — inline RP breakdown in one tight card
- 📊 **Compact stats** — kills/deaths/accuracy/ranked in a slim row
- 🏆 **Top-5 standings** — only the top 5 shown, no long list pushing buttons away
- ↔️ **Two-column landscape** — rank + stats on the left, standings on the right
- 🔘 **Fixed footer buttons** — Next Match / Quit to Lobby always visible, never covered, no scroll needed
- 🖥 **Desktop compact too** — same tighter result screen on Windows

### Notes
- Rank Points/profile still live for the session only (no account backend yet)
- Real-phone feel still needs playtest confirmation per device

## v2.4.0 — Mobile Fix (2027-01-02)

Found by playtesting on a real phone (Windows was smooth, mobile was hard) and fixed. No new content; desktop unchanged.

- 🏅 **Rank-up card** — promotion message is now a small top-corner card; it no longer covers the Next / Exit / Quit to Lobby buttons in mobile landscape or on desktop
- 📜 **Result & pause screens** — scrollable in mobile landscape, action buttons fixed at the bottom and always reachable
- 🎚 **Touch sensitivity** — default raised to 135% with a sensitivity slider in the lobby
- 🎯 **Aim assist** — gentle snap/slowdown near enemies so touch aiming is fair
- 🔘 **Bigger FIRE/AIM buttons** — thumb-friendly size and placement
- 🕹 **Floating joystick** — movement joystick starts where your thumb touches
- 🧭 **Gyro aim** — optional toggle, off by default, permission-safe
- 📱 **Compact landscape HUD** — safe margins, screen stays clear
- 💥 **Hit feedback** — clearer hit markers and damage numbers on mobile
- ⚡ **Auto smooth graphics** — automatic step-down when frame rate drops, less buggy feel on weaker phones
- 🤖 **Fairer bots** — slightly easier bots on touch devices

### Notes
- Rank Points/profile still live for the session only (no account backend yet)
- Real-phone feel still needs playtest confirmation per device

## v2.3.1 — Playtest Bugfix (2027-01-01)

Found by playing the game end-to-end (lobby → match → pause → rematch) and fixed:

- ⚡ **Rematch freeze** — Play no longer rebuilds the whole map every time; same-map rematch only resets props/health/bots
- 🧹 **GPU memory leaks** — map/gun/bot/FX resources are disposed properly between matches
- 📱 **Multi-touch camera yank** — joystick/fire fingers no longer yank the camera
- 🖱 **Click-to-lock firing** — clicking to lock the mouse no longer fires a shot
- ⏸ **Esc pause** — leaving pointer lock now auto-pauses instead of the game running on
- 🔄 **Portrait rotate gate** — bots no longer shoot you behind the rotate prompt
- 🐢 **Low-FPS slow-motion** — game speed stays real-time on slower phones
- 🧱 **Through-wall bot hits** — bots re-check line of sight per shot, no more burst hits through walls
- ⌨️ **Enter restart** — a focused Play button no longer restarts the match on Enter/Space
- ⏱ **Stale timers** — airstrike/reload timers from the previous match no longer fire in the next one
- 🛡 **Spawn protection** — 1 second of protection after spawning

### Notes
- Rank Points/profile still live for the session only (no account backend yet)
- Post effects still activate on a real GPU with WebGL fallback

## v2.3.0 — Ranked System & 3D Model Upgrade (2027-01-01)

PUBG / CODM-style ranked play plus a full 3D modelling pass:

- 🏅 **Season 1 Dhaka Ranked** — Rookie (Bronze) → Veteran (Silver) → Elite (Gold) → Pro (Platinum) → Master (Diamond) → Grandmaster (Crown) → Legendary (Ace) → Conqueror
- 🔢 **Divisions & Rank Points** — every tier has V→I divisions; lobby rank strip opens the full Ranked Ladder with protection rules
- 📊 **RP breakdown** — end-of-match Rank Points from win/kills/headshots/MVP/streak/accuracy, promotion banner, rank protection and win-streak bonus
- 🎖 **Rank emblems** — shown in HUD, leaderboard and profile
- 🪖 **Soldier model** — camo uniform, articulated arms, helmet/NVG/radio/chest-rig kit
- 🔫 **View-gun** — rails, red-dot sight, sling and camo sleeves
- 🚌 **World models** — bus/CNG/rickshaw mirrors, grille, cage, spokes and mudguards; building parapets, shopfronts, rooftop dishes/solar/railings; branched layered trees, detailed wheels, contact shadows
- ✨ **Graphics polish** — 512px textures, camera-tracking crisp shadows, sky haze + sun halo, aerial-perspective fog and sharpening on top of the HDR bloom/SSAO/PBR pipeline

### Notes
- Rank Points/profile live for the session only (no account backend yet)
- Post effects still activate on a real GPU with WebGL fallback

## v2.2.0 — Graphics Overhaul (2027-01-01)

Full HDR graphics pipeline, still a single file with no download:

- ✨ **Post-processing** — two-level bloom, depth-based SSAO, sun lens flare, ACES tonemapping + colour grade, chromatic aberration, film grain and MSAA anti-aliasing
- 🌅 **Lighting & sky** — PMREM/PBR environment lighting and a procedural shader sky (sun disc + animated fbm clouds)
- 🌊 **Shader water** — animated water with fresnel reflection, sun glint and foam in Hatirjheel, Puran Dhaka and Cox's Bazar
- 🏢 **Detailed world** — building facades with bump + emissive window maps, wet-road PBR reflections in rain, lamp halos, instanced grass/debris ground detail
- 🚀 **Ultra mode** — new Ultra graphics setting alongside Auto/High/Low; Auto scales quality by FPS, and software WebGL falls back to direct rendering so the page still loads

### Notes
- Post effects (bloom/SSAO/flare) activate on a real GPU; they were verified by source/shader review, not visually in the headless audit browser
- Profile/leaderboard remain session-only; WebGPU FX still need a supporting device with WebGL fallback

## v2.1.0 — Desktop, Controller & Mobile Landscape Controls (2027-01-01)

Three-way control support, so the game plays properly on every device:

- 🖥 **Desktop** — WASD + mouse with pointer lock on Play; touch buttons hidden on desktop
- 🎮 **Controller** — left stick move, right stick look, RT fire, LT aim, A jump/Play, B crouch, X reload, Y airstrike, LB grenade, RB/L3 sprint, Start pause, Back leaderboard, D-pad changes map/gun in the lobby, vibration on shoot/hurt/kill, connected-controller status chip
- 📱 **Mobile landscape** — Play tries fullscreen + landscape lock; compact landscape lobby and notch-safe HUD; joystick pushed fully = sprint
- 🔄 **Portrait rotate prompt** — playing in portrait shows a rotate-to-landscape prompt, with a "play in portrait anyway" option
- Lobby now shows Desktop / Controller / Mobile status chips, a Landscape button, and a 🕹 Controls overlay with the full mapping for all three

### Notes
- Orientation lock depends on the browser (no lock on iOS — the rotate prompt guides you instead)
- Verified with a simulated Xbox controller and portrait/landscape touch layouts; real-device feel may vary

## v2.0.0 — Squad, Voice & Cox's Bazar (2027-01-01)

Eight improvements shipped in one release:

- 👥 **Multiplayer** — 4v5 Squad Team Deathmatch (squad bots fight on your side) and real WebRTC peer-to-peer rooms: create a room, share the code, position/shots/chat sync with your friend, no server needed
- 🎙 **Voice chat** — mic on/off, mute, **V** push-to-talk, mic level meter; hear your room partner when connected
- 💥 **Physics** — red explosive barrels with chain explosions, knockable crates, rolling beach ball, gravity and bounce on props
- 🗺 **New map: Cox's Bazar** — Sugandha Beach with sea, palm trees, umbrellas, lifeguard tower, boats and hotels
- 🏆 **Leaderboard + login** — callsign/avatar profile, XP and levels, live standings (hold **Tab**); profile lives for the session
- ⚡ **WebGPU** — GPU rain/dust particle FX where supported, automatic WebGL fallback with an on-screen chip
- 🪖 **glTF model** — detailed soldier model (`bengal-soldier.glb`, embedded) loaded into every map
- 📱 **PWA** — manifest, icon and Install App button; use Add to Home Screen (offline service worker cannot be hosted on this setup, so offline play is not guaranteed)

### Fixes
- Peer-name XSS in multiplayer room fixed (names are escaped)
- HUD overlaps fixed on portrait phones (airstrike bar, scorebar, gun crop, button text)

## v1.1.0 — Bangla War
- Renamed from Dhaka Strike to **Bangla War (বাংলা ওয়ার)**
- New map: Puran Dhaka (alleys, tea stalls, launch ghat)
- New weapon: Shapla SMG
- Weather: Brishti (rain/thunder) and Bikel (golden hour)
- Grenade, crouch, health packs, damage numbers, hit-direction indicator
- Double/triple kill banners, bot names + crouch AI
- Shell casings, weapon sway, camera shake, ambient city sound
- Auto/High/Low graphics, FPS meter, fullscreen button

## v1.0.0 — Dhaka Strike
- Mirpur Circle and Hatirjheel maps
- Royal Bengal AR and Kalboishakhi sniper
- Team Deathmatch vs 5 bots, minimap, killfeed, ranks, airstrike
