# Toucan Flight

A single-file, offline 3D bird flight and combat game built with three.js. Fly a toucan (or goose, cardinal, eagle, hummingbird) across six biomes, eat, drink, fight rival birds and rats, **evolve through four life stages**, and play through a full **day/night cycle**. Supports **online multiplayer** for up to 8 players.

Everything (models, fonts, three.js, PeerJS) is embedded in `index.html` (~21 MB), so there is nothing to build.

## Play

Open `index.html` in a modern browser, or host it:

### GitHub Pages
1. Push this repo to GitHub.
2. **Settings → Pages → Deploy from a branch → `main` / root.**
3. Open `https://<your-user>.github.io/<repo>/`.

> The file is ~21 MB. GitHub allows files under 100 MB, so it is fine, though you may see a size warning above 50 MB only.

## Multiplayer

Open the **Multiplayer** box on the start screen.

- **Host:** enter a name, click *Host room*. Share the 5-letter code or the *Copy invite link* URL (`...?room=CODE`).
- **Join:** enter the code and click *Join*, or just open the invite link.
- Host can toggle **PvP**. Players see each other, name tags, health, and a shared time of day. KOs are credited and shown in a kill feed.
- New lives get 3 seconds of spawn protection.

How it works: peer-to-peer WebRTC through [PeerJS](https://peerjs.com). The host is the hub (star topology), so there is no game server to run. The page uses PeerJS's free public broker only to introduce players.

Limitations:
- AI birds and rats are **not synced**; each player sees their own.
- STUN only, no TURN relay. Players behind strict/symmetric NATs or some corporate networks may be unable to connect.
- The public broker is best-effort. To self-host, run [peerjs-server](https://github.com/peers/peerjs-server) and edit `NETCFG` near the top of the networking code in `index.html`:
  ```js
  NETCFG.host="your.server"; NETCFG.port=443; NETCFG.secure=true; NETCFG.path="/";
  ```
  You can also add a TURN server to `NETCFG`'s ICE server list.
- Peers are trusted (no anti-cheat).

## Growth

Youngster → Teen → Adult → Elder, unlocked by time played, KOs and distance flown. Press **K** when ready to cocoon, then spend skill points (Speed, Agility, Vitality, Power, Metabolism). **U** reopens the skill panel, **G** minimises the growth panel.

## Settings
Open **Settings** from the start/pause menu (press **Esc** in game to reach it). Options: mouse sensitivity, invert vertical, field of view, graphics quality (Low / Medium / High render resolution), shadows, bloom glow, and day length (3–30 minutes). They are saved in your browser (`localStorage`).

## Controls
See the in-game help (**H**). Highlights: mouse to steer, **K** cocoon, **U** skills, **G** growth panel, **M** map.

## Credits
3D models from Sketchfab, **CC-BY 4.0** unless noted:
- Toucan: Pigcraft · Snow Goose, Northern Cardinal: iRahulRajput · Hummingbird: Animal Animator
- Eagle: kenchoo (**CC-BY-NC 4.0, non-commercial only**)
- Maple Tree: atrodler · Coconut Palm: iGauravRajput · Tree: 00amza · Pine Tree: Wersaus33
- Low Poly Shrub: Chanti · Cliff Shrub: Natural_Disbuster · Cactus: upeglnf951
- Black Rat: Nestaeric · Rat: rhcreations

Libraries: [three.js](https://threejs.org) r128 (MIT), [PeerJS](https://peerjs.com) 1.5.4 (MIT). Fonts: Barlow and Barlow Condensed (SIL Open Font License).

**Licensing note:** because the Eagle is CC-BY-NC, don't use this project commercially unless you remove or replace it.
