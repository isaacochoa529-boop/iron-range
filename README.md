# Iron Range 🎯

A 3D browser gun range in one HTML file (Three.js r128): pistol, AK-47 and a bolt-action sniper with real bullet drop, physical destruction, PC + phone + VR (WebXR), and live multiplayer.

## Play
Open `index.html` in a browser (or turn on GitHub Pages for this repo and open the Pages link).

| | PC | Phone | VR |
|---|---|---|---|
| Fire | Left mouse | FIRE | Right trigger |
| Aim | Right mouse | AIM | Your hands (two-hand grip: left squeeze on the handguard) |
| Reload | R | RELOAD | A |
| Switch weapon | 1 2 3 / wheel | SWAP | B / Y |
| Move / jump / crouch | WASD / Space / C | stick / JUMP / CROUCH | left stick / X / real crouch |
| Sprint · hold breath | Shift | | |
| Fire mode · inspect · taunt | V · F · T | | left trigger (fire mode) |
| Chat · callouts · voice | Enter · 4–8 · M | 💬 · 📢 · 🎙 | left stick click = ping |

## Multiplayer
- **Inside Claude:** uses the artifact "room" capability. Everyone with the artifact open joins.
- **GitHub Pages / anywhere else:** peer-to-peer WebRTC through the free PeerJS broker. Pick a room code on the start menu and hit **Copy invite link**; friends who open the link join your room. The first player hosts; if the host leaves, someone else takes over.
- **Voice chat (GitHub version):** press 🎙 or **M**. It's proximity voice: players sound like they're where their soldier is.
- **Chat:** Enter (💬 on phones). **Callouts:** keys 4–8 (📢 on phones, left stick click in VR pings ENEMY HERE).
- **VR players** show their real head and hand movement on their avatar.

## Roadmap
- [x] Real VR arm/head tracking on avatars
- [x] Text chat + quick callouts + ping markers
- [x] Voice chat (proximity, GitHub version)
- [x] Standalone multiplayer for GitHub Pages
- [ ] Callout wheel in VR
- [ ] TURN relay for players behind strict networks

## Secrets
There are some. 🤫
