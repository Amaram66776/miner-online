SCP ARENA — CARTOON EDITION 6.0
==========================
3D FPS, Three.js 0.160.0, Node.js 20+, HTTP multiplayer.

DEPLOY ON RENDER
1. Unpack ZIP. Upload ALL EIGHT files to the root of the same GitHub repository:
   index.html, server.js, package.json, README.txt, game.js, style.css, assets.webp, ui.webp.
   Do not upload the ZIP itself. Commit changes to main.
2. Render Web Service: Node; Build Command: npm install; Start Command: npm start.
   Root Directory: empty, Auto-Deploy enabled or Manual Deploy -> Deploy latest commit.
3. Open the existing Render URL in a browser on both phones. One player selects a map,
   team, and bot count, creates a room. Share the six-character code. The other player
   selects a team and joins with that code. Both use the room creator's map/bot count.
4. Use the fullscreen button (availability depends on the browser).

FEATURES
Four maps: Zone 19, Dock, Desert, Neon. Up to 10 human players and 6 neutral bots.
Bots attack both factions and one another. Blue and Red teams, no friendly fire.
Six weapons: rifle, SMG, shotgun, sniper, pistol, LMG. Reload, sprint, aim zoom, ESP
available to all, minimap, scoreboard, respawn, 8-minute rounds.
Events: damage boost, regeneration, sprint boost, ammo refill. Team score includes
eliminations of opponents and neutral bots. Rooms live in server memory.
New generated cartoon artwork cropped into material textures, map cards, weapon icons and a character banner. Real UI is CSS/HTML. Rounded procedural models, toy-colored blasters, bright lighting, sky clouds and soft character contact shadows.
Map card imagery is concept art; 3D geometry is procedural, not a reconstruction of it.

CONTROLS
PC: WASD / arrows, mouse look, LMB fire, RMB aim toggle, Shift sprint, R reload,
B weapon, E ESP, Tab scoreboard, 1–6 weapon selection.
Mobile: left joystick, drag on scene for view, fire button (hold), run toggle,
reload, aim toggle. Use landscape and fullscreen where supported.

TESTING / LIMITATIONS
Node syntax checks and two-client HTTP regression tests for this edition.
WebGL rendering and actual mobile frame rate are not verified in this environment.
Free Render instances may sleep. Restart/deploy resets room state. Internet is
required. Code is a casual prototype, not hardened against all abuse. No guarantee
of lag-free performance. Graphics quality can be reduced in settings.

SCP references: SCP Foundation community, https://scp-wiki.wikidot.com/ ;
SCP-derived references subject to CC BY-SA 3.0, https://creativecommons.org/licenses/by-sa/3.0/ .
No SCP article text or external character artwork is bundled. Generated artwork and
procedural models are used for this game. No Codex used.
