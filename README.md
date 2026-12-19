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

- Homepage over the live scene: PLAY starts the current mission directly
  (fade → objective → 3-2-1 countdown → drive). MISSIONS / GARAGE /
  SETTINGS are optional.
- 24 long missions (8 per map, 3.0–8.0 km, 10–20 checkpoint gates along
  the dirt road): time trial, treasure collect, destruction, river ford
  and delivery. Stars by time/objective; coins + gems as rewards.
- Maps: Green Field open; Desert unlocks at 15 stars, Snowfield at 30.
  Clicking a locked map shows a locked popup (background does not change);
  clicking an unlocked map switches the live scene theme.
- Garage: paint colors + Engine/Tires/Boost/Armor upgrades that really
  change acceleration, top speed, grip, boost and crash slowdown.
- Progress (coins, gems, stars, unlocks, paint, upgrades, settings) is
  saved in the browser via localStorage. Settings has a reset option.
- HUD: objective + direction arrow, compass, minimap, speedometer and
  boost stamina. Esc pauses.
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
