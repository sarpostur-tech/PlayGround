# The Last Light — Blackwater County

A compact, browser-playable first-person survival horror game prototype. Built with Three.js using procedural geometry and Canvas textures (no asset downloads/build step required).

## Run

Serve this folder over HTTP (ES modules require a web server), for example:

```bash
python3 -m http.server 3002
```

Then open `http://localhost:3002` in a modern desktop or mobile browser. The Three.js module is loaded from jsDelivr, and the title-screen backdrop uses Unsplash, so the initial load needs internet access.

## Controls

- **WASD** move, **mouse** look; **Shift** sprint, **Ctrl** crouch
- **Left click** fire, **F** melee, **R** reload
- **E** interact with doors, loot, vehicles, pickups, and the safehouse cot
- **1** water, **2** food, **3** bandage, **4** ammo; **I** inventory/crafting
- Click the game view to recapture the mouse after closing inventory
- Touch devices have a virtual movement stick and action buttons

Loot supplies, manage hunger/thirst/stamina, craft bandages, and rest at the safehouse. Gunshots and opened doors draw nearby zombies. The abandoned sedan can be driven while it has fuel. A day-to-night lighting cycle, fog, rain, ambient sound, positional-style zombie cues, and roaming/alert AI run during play.

This is a self-contained indie-scale game build: the world and character animations are procedural rather than photoreal scans or motion-captured assets. It is designed to be playable and extensible, not to claim production-studio asset fidelity.
