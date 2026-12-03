# Callie's Heist

A sneaky 3D cat caper for the browser. Callie the calico cat creeps through the Grand Whisker Museum at night to snatch the Moonstone, then roams free around Barkington Manor, a whole house and garden full of treasures.

**Play:** https://markwarddesign.github.io/callies-heist/ · part of the [Game Clubhouse](https://markwarddesign.github.io/)

## The game

- **Whiskerton**, the town that joins it all: Callie starts at her cottage and walks the streets, alleys and rooftops. Walk into a glowing door to start that place's heists; finish one and you come back out on the street. Barkington Manor's gate opens after your first museum heist. The Night Aquarium, the bakery and the station are coming soon. There are 14 fish treats hidden around town, two of them up on the bakery roof.
- **Grand Whisker Museum**, 3 heists: **The Lobby** (keycard), **Hall of Statues** (vault key), **The Moonstone Vault** (the Moonstone).
- **Barkington Manor**, one open level: two storeys and a walled garden. Steal at least 3 of 5 treasures in any order. Cat tricks: jump through open windows, sneak through cat flaps, climb the ivy, hide under beds and tablecloths, and paw vases off tables so guards go to investigate. Creaky boards wake sleepy butlers, and the pond sends Callie back (cats hate water).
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
| Paw (knock things off tables) | F | Paw button |
| Town map (click a place to travel there) | Tab | Map button |
| Pause / restart / mute | P or Esc / R / M | II button |

Gamepads work too (A jump, B or left trigger sneak, X paw, Start pause).

## Tech

One static `index.html`, no build step. 3D with [Babylon.js](https://www.babylonjs.com/) from a CDN, the Fredoka font, and a tiny WebAudio synth for sound effects and the sneaky bass line. Levels are ASCII maps in the `LEVELS` array at the top of the script. Open levels (like the manor) have one map per storey plus stairs, and guards path-find around the house when they investigate a noise.

Run locally with any static server, e.g. `python3 -m http.server`.
