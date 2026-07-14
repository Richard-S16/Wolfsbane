# Wolfsbane

A first-person raycasting maze. Single HTML file, no deps, no build step.

## Run
Double-click `index.html`.

## Goal
Collect every glowing orb, then reach the green gate to escape. Time is tracked.

## Controls
- **W / S** — move forward / back
- **A / D** — strafe left / right
- **← / →** — turn
- **Click** — toggle mouse-look (pointer lock); move mouse to turn, Esc to release

## Notes
- Maze is regenerated every restart — recursive backtracker, always solvable.
- 17×17 grid capped at 900 cast rays; fog + vignette darken distance for ambience.
- Minimap (top-right) shows walls, orbs (gold), gate (cyan), and your facing.
- Pickup chime + escape chord are synthesized via Web Audio (fires after first key/click).