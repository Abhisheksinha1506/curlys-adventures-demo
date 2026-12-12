# Curly's Adventures — Fan Tribute

![Concept art: Curly, a kid with springy hair, leaps between floating islands to catch golden stars before the flag.](docs/concept-art.svg)

## Overview
"Curly's Adventures" survives as an **InstallShield demo package** —
`SETUP.INI` names it `Curly's Adventure Demo` and demands 475 MB of free
disk, while a stub `README.TXT` contains only InstallShield placeholder
text. The actual game lived inside ~148 MB of `.cab` archives that were
never extracted into this package. This tribute invents the most
defensible game the evidence supports: a cheerful side-scrolling
**platformer adventure** starring a curly-haired kid named Curly, who
hops through three worlds collecting stars and racing hazards to a flag.

## What the archive proves
- `Curly_demo/SETUP.INI` — `[Startup] AppName=Curly's Adventure Demo`,
  `FreeDiskSpace=475` — a substantial late-90s Windows demo
- `Curly_demo/` — InstallShield files: `SETUP.EXE`, `data1.cab`,
  `_sys1.cab`, `setup.ins`, `lang.dat`, plus `.exe`, `.dat`, `.tag`,
  `.bmp` payloads (16 files, ~148 MB total)
- `README.TXT` — literally "Add your readme file in the Setup Files pane
  of the InstallShield IDE" — the developer never wrote one
- Title semantics — "Adventures" suggests adventure; the name "Curly"
  suggests a character (likely a kid with curly hair)

Everything else — genre details, characters, items, enemies, levels — was
labeled Unknown by the audit docs, and rightly so.

## Features
- **Side-scrolling platformer** — run, jump with coyote time, land on
  floating platforms across three themed worlds.
- **Curly, the curly-haired kid** — signature springy hair drawn as a
  curl cluster, orange shirt, blue pants; the tribute's visual identity.
- **Stars & score** — golden stars to collect (+50 each), flag finish
  bonus (+300 + star bonus).
- **Two hazard types** — patrolling spike-balls that pace platform edges
  and static spike traps; three lives, knockback + invulnerability frames.
- **3 levels** — Sunny Meadow, Twisty Woods, Starfall Summit — with
  increasing platform complexity and hazard density.
- **Headless sim** — `sim.js` runs under Node; 16 smoke checks cover
  movement, jumping, falls, hazards, stars, goals, campaign win, and
  game over.

## How to play
Open `game/index.html` in any modern browser.

- **← / → or A / D** — run
- **↑ / W / Space** — jump
- **Enter** — start / return to title

Collect stars, avoid the red patrol hazards and brown spike traps, and
reach the golden flag at the end of each world. Three hits ends the run;
clearing all three levels wins the adventure.

## Getting started
```bash
open game/index.html                 # macOS
python3 -m http.server -d game 8000  # or serve statically

node game/tests/smoke.js             # 16 headless checks
```

## Game content
Each level is a hand-tuned platform layout: a ground row, floating
platforms, star placements, patrol paths, and a flag goal. The player has
3 lives; hazards knock back with brief invulnerability; falling off the
world costs a life and respawns. Level clear auto-advances; final level
shows ADVENTURE COMPLETE.

## Project structure
```
game/js/data.js     — 3 level definitions, hazards, player tuning
game/js/sim.js      — pure sim: platform physics, hazards, stars, goals
game/js/render.js   — side-view canvas renderer + HUD
game/js/game.js     — input + loop
game/tests/smoke.js — 16 headless checks
docs/  wiki/        — build plan, known issues, tribute docs
```

## Controls reference
| Input | Action |
|---|---|
| ← / → or A / D | Run left / right |
| ↑ / W / Space | Jump (with coyote-time forgiveness) |
| Enter | Start / return to title |

Physics constants live in `DATA.player`: speed 240 px/s, jump velocity
-560, gravity 1500, coyote window 0.1 s. Patrol hazards move at 70 px/s
and bounce between platform edges; spike traps are static damage zones.
Hearts display lives; score combines stars and level bonuses.

## Roadmap / known issues
Everything gameplay-related is invented — only installer metadata
survives. If the original `.cab` files ever surface, real assets could
replace the procedural art. See `docs/KNOWN_ISSUES.md` and `TODO.md`.

## Design notes
The tribute leans into what little evidence exists: a kid-friendly
adventure with a memorable character. Curly's curls are the signature
visual, the platformer genre matches "Adventures" better than a
point-and-click for a demo this size, and the star/flag/hazard loop is
the genre's most proven formula. Coyote time and knockback-invulnerability
keep it forgiving for the likely young audience.

## Background
Curly's Adventures appears to be a small late-90s Windows game demo
distributed through InstallShield — typical of the shareware and
kid-game scene of the era. The placeholder README suggests a solo or
micro-team developer.

## Credits
Fan tribute built by Game Factory. No original assets used or reproduced.

## Disclaimer
Unofficial fan work for preservation and education; not affiliated with
the original developers.

## License
MIT — see LICENSE.
