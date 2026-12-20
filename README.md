# SKYWARD RINGS — Dawn Patrol

[![make.fun](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/onichan179/skyward-rings-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/onichan179/skyward-rings-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An original offline flight game for the desktop browser. You fly a little
dawn-patrol plane in chase view over a river valley at sunrise — snow-capped
ranges, pine woods, a winding river, birds and clouds — thread all **8 glowing
rings**, then line up and land gently on the strip beside the hangar and tower.

The aircraft stays in frame with lit instruments: an altimeter and airspeed
dial, an attitude indicator, a heading compass strip, throttle and boost bars,
a vertical-speed readout, a next-ring direction card and a PULL UP warning.
Stall if you get too slow, crash if you meet the ground hard or off-strip,
and score for every ring plus a smooth touchdown.

## Play

Open `game/index.html` in a desktop browser — no network, no build step.

- **Arrows / WASD or mouse** — steer (roll and pitch)
- **Shift / Ctrl** — throttle up / down
- **Space or mouse click** — boost
- **P** — pause, **R** — restart, **Enter** — start

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to the output directory and writes `dossier.json` via `vendor/makefun-game.ts`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshots in `screenshots/` are real renders of the game's own code
(title, ring run, and the landing approach).
