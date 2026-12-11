# Putty Patrol

A first-person browser game set in an autumn forest. Hunters are stalking the deer; you're an animal rights vigilante with a homemade putty launcher. Track them down on the radar and splat their rifles to jam them before they take the shot.

**Play:** https://jimstreit.github.io/putty-patrol/

## Controls

| Keyboard | Action |
|---|---|
| ↑ / ↓ (or W / S) | Forward and back · hold Shift to sprint |
| ← / → (or A / D) | Step left and right · hold Shift to turn instead |
| Space (or click) | Fire putty · hold to keep firing |
| Mouse | Look |
| R | Reload |
| J | Jump |
| Enter / Esc | Pause and show controls |

On phones and tablets: drag the left side to move, drag the right side to look, and hold the pink button to fire.

## Rules

- One splat on a rifle jams it; body hits take two.
- A red **!** (and a red ring on the radar) means a hunter is aiming.
- Lose five deer in one wave and the hunters win. The count resets each wave.

## Tech

A single `index.html` using [three.js](https://threejs.org/) r128 from cdnjs. No build step.
