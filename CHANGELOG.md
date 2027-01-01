# Changelog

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
