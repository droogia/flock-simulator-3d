# Flock Simulator 3D

Play live at  https://droogia.github.io/flock-simulator-3d/

Boids flocking in 3D, rendered with [Three.js](https://threejs.org/). Each version is a single self-contained HTML file, so there is no build step. Open one in a browser.

Three.js r128 is loaded from cdnjs, so you need an internet connection the first time you open a file.

For the 2D version, see [flock-simulator](https://github.com/droogia/flock-simulator).

## Versions

| File | Description |
| --- | --- |
| `flock-simulator-3d.html` | Plain 3D flocking: separation, alignment, cohesion |
| `flock-simulator-3d-predator-prey.html` | Adds predators that hunt the flock, and prey that flee |

## Features (both versions)

- Up to 1,200–1,500 boids drawn as instanced meshes
- 3D spatial hash for neighbor lookups
- Custom orbit camera: drag to rotate, scroll or pinch to zoom, optional auto-rotate
- Click without dragging to place an attractor in 3D space; "Clear" releases the flock
- Soft bounding box that steers boids back inside, with adjustable size
- Live controls panel (⚙ button, top-right) for all flocking parameters
- Pause with Space

### Plain 3D version

- Color modes: acid green, hue cycle, by speed, by depth
- Presets: **Flock**, **Fish School**, **Chaos**

### Predator / prey version

- **Prey** (green) flock normally and flee predators within a fear radius, fleeing harder the closer a predator gets
- Optional panic speed boost lets a chased prey briefly exceed its normal top speed
- **Predators** (red, larger) pick the nearest prey in detection range and pursue its predicted future position
- Predators keep loose pack cohesion with each other
- A prey within the capture radius is eaten; by default it respawns elsewhere so the population doesn't run out
- HUD shows live prey, predator and eaten counts
- Presets: **Balanced**, **Wolf Pack**, **Swarm Evade**

## Controls

| Input | Action |
| --- | --- |
| Drag | Orbit camera |
| Scroll / pinch | Zoom |
| Click (no drag) | Place attractor / food |
| Space | Pause / resume |
| ⚙ Controls | Open the parameter panel |

## Running

Use the live link above, or clone or download the repo and open `index.html` (a launcher for both versions) or either HTML file directly in a modern browser with WebGL support.
