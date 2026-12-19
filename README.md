# Mossroad Expedition

Game 03 by MD. Omar Faruk. Mossroad Expedition is a single-file off-road driving game over procedural terrain, built with Three.js WebGPU and Rapier physics (loaded from CDN).

## Controls

- **WASD / Arrow Keys** – Drive (desktop game)
- **Shift** – Boost
- **Space** – Jump
- **R** – Reset
- **P** – Debug
- **O** – Orbit camera

## Notes

- WebGPU needs a recent Chrome or Edge browser.
- Open `index.html` through a web server / live link (module imports need http/https, not `file://`).

- The mustard-orange off-road SUV car is built procedurally in code (no external 3D model files needed).
- Map themes: Green Field is the default. Add `?theme=snowfield` or `?theme=desert` to the URL for the other maps.
- Performance: scatter renders only around the car (225 cells max, detail props near the car only), pixel ratio capped at 1.5 with auto-quality fallback, 1024 shadow map — tuned for long sessions without lag/freeze.

## Full game

- Homepage with a hero background image per map (Green Field / Desert /
  Snowfield — clicking a map card switches the homepage, loading, pause
  and result background to that map): PLAY starts free-collect driving directly
  (fade → objective → 3-2-1 countdown → drive). MISSIONS opens the
  24 long missions (8 per map); GARAGE / SETTINGS are optional. Both
  modes work, with per-mode HUD and mission result screen.
- **TEST MODE (current build):** everything is unlocked for playtesting —
  all maps, all 24 missions, and a starting grant of 99,999 coins,
  99 diamonds and 90 shards so garage upgrades can be tried. Reset All
  returns to this test grant. Before production release set
  `TEST_MODE = false` in `index.html` to restore normal balances/unlocks.
- Free collect: spinning coins (+10) and faceted gem shards sit sparsely
  along roadsides with a few scattered in the field (streamed per cell
  around the car). 100 shards forge 1 diamond. HUD shows coins,
  shards x/100 and diamonds; all saved.
- Road network: 3 main north-south dirt roads, 2 side roads and east-west
  cross roads every ~260 units, shader-drawn with flattened drivable
  benches. Where a road crosses a lake it becomes a shallow ford causeway
  (never a deep drop). Minimap shows the network and nearby collectibles.
- Maps: Green Field open; Desert unlocks at 1 diamond, Snowfield at 3.
  Clicking a locked map shows a locked popup (background does not change);
  clicking an unlocked map switches the live scene theme.
- Garage: 6 paint colors + Engine/Tires/Boost/Armor upgrades bought with
  coins; upgrades really affect acceleration, top speed, grip, boost and
  crash slowdown.
- Settings: sound volume, mute/unmute and reset progress only
  (customization sliders hidden for now, code kept).
- Progress (coins, shards, diamonds, distance, paint, upgrades, theme,
  settings) saves in browser localStorage.
- Car engine sound uses real recorded engine loops — "racing car engine
  sound loops" by domasx2, CC0 (public domain), from OpenGameArt.org —
  six RPM loops embedded in the page and crossfaded by revs/speed/throttle
  with playback-rate pitch tracking, plus boost intake and surface-shaped
  tire noise. Other effects are procedural WebAudio, mixed through a
  gentle EQ + compressor + generated reverb: (grass/dirt/sand/snow/water),
  musical checkpoint/treasure/coin bells, richer countdown and result/
  unlock fanfares, layered crash/smash with debris, splash with droplets,
  soft wooden UI clicks, and ambient wind with occasional birds in Green
  Field (stronger wind in Desert, sparse in Snowfield). Use the speaker
  button on the homepage/HUD or Settings → Sound effects for volume and
  mute (saved in the browser).
