# Callie's Heist

A sneaky 3D cat caper for the browser. Callie the calico cat creeps through the Grand Whisker Museum at night to snatch the Moonstone, slipping past guard dogs, security cameras and laser beams.

**Play:** https://markwarddesign.github.io/callies-heist/ · part of the [Game Clubhouse](https://markwarddesign.github.io/)

## The game

- 3 heists: **The Lobby** (keycard), **Hall of Statues** (vault key), **The Moonstone Vault** (the Moonstone).
- Guards and cameras see in yellow cones. Stand in one and their meter fills (**?**); fill it and you're caught (**!**) and sent back to the last checkpoint.
- Hide behind pedestals, plants and statues. Sneaking makes Callie lower, quieter and slower to spot. Running near a guard makes noise.
- Lasers: jump over low beams, sneak under high beams, wait out blinking beams.
- Three stars per level: escape, collect every fish treat, never get caught. Stars and best times are saved in `localStorage`.

## Controls

| | Keyboard | Touch |
|---|---|---|
| Move | WASD / arrows | drag on the left side |
| Jump | Space | Jump button |
| Sneak | hold Shift (or C) | Sneak button (toggle) |
| Look around | drag the mouse, Q / E, scroll to zoom | drag on the right side |
| Pause / restart / mute | P or Esc / R / M | II button |

Gamepads work too (A jump, B or left trigger sneak, Start pause).

## Tech

One static `index.html`, no build step. 3D with [Babylon.js](https://www.babylonjs.com/) from a CDN, the Fredoka font, and a tiny WebAudio synth for sound effects and the sneaky bass line. Levels are ASCII maps in the `LEVELS` array at the top of the script, so new heists are easy to add.

Run locally with any static server, e.g. `python3 -m http.server`.
