# Terrain Vehicle – WebGPU

Game 03 by MD. Omar Faruk. A single-file off-road driving game over procedural terrain, built with Three.js WebGPU and Rapier physics (loaded from CDN).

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
