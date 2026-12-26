# Tiltfall

A mobile-first Vampire Survivors-style roguelike game where you calibrate your phone's resting angle and tilt relative to it to move.

**Play online:** https://obelixix.github.io/tiltfall/

## Features

- **3D Gravity-Vector Tilt Calibration:** Set any comfortable resting angle (flat on a table, lounging at 45°, or upright) and tilt relative to that neutral plane. Automatically adjusts for portrait and landscape orientations.
- **One-Tap Re-centering:** Tap **◎ Set Neutral** anytime mid-run (or press `R` on desktop) to immediately reset your neutral angle.
- **Live Spirit-Level HUD:** Real-time tilt dot, deadzone ring, and degree offset (`ΔX°, ΔY°`).
- **Tunable Feel:** Adjust deadzone (`1°–12°`), max tilt sensitivity (`8°–35°`), and invert X/Y axes inside the Pause menu (`⏸`). Settings and best scores are saved in `localStorage`.
- **Desktop Fallback:** Move with `WASD`, Arrow keys, or click/touch-drag anywhere in the arena.
- **Roguelike Loop:**
  - **5 Auto-Attacking Weapons:** Lantern Bolt, Orbital Wards, Frost Nova, Chain Spark, and Sunfire Lance.
  - **5 Passive Upgrades:** Swift Boots, Lodestone, Vigor Charm, Warhorn, and Haste Sigil.
  - **Escalating Waves:** Ash Crawlers, Moss Brutes, Wisp Weavers, and a **Dread Warden** mini-boss every 60 seconds.
  - **Procedural Web Audio:** Built-in synth chimes, impacts, and level-up fanfares with a mute toggle.

## Playing on Your Phone

1. Open [https://obelixix.github.io/tiltfall/](https://obelixix.github.io/tiltfall/) in Safari (iOS) or Chrome (Android).
2. Tap **Enable Tilt Sensor** (iOS requires a tap to grant motion sensor access).
3. Hold your phone however feels comfortable and tap **Set Neutral Angle**.
4. Tap **Start Run** and tilt to dodge, kite, and collect XP shards!

## Local Development

It's a single self-contained `index.html` file with zero external dependencies. Open it directly in any modern browser (note that mobile tilt sensors require HTTPS).
