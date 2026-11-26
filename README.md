# Aurora Run

[![make.fun · best-flight-game-20261126-0057](https://make.fun/badge/best-flight-game-20261126-0057.svg)](https://make.fun/bounty/best-flight-game-20261126-0057?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057)
[![rank](https://make.fun/badge/best-flight-game-20261126-0057/Bawuk12/aurora-run/rank.svg)](https://make.fun/bounty/best-flight-game-20261126-0057/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057)
[![reward](https://make.fun/badge/best-flight-game-20261126-0057/Bawuk12/aurora-run/reward.svg)](https://make.fun/bounty/best-flight-game-20261126-0057?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057)

A tiny flight game in one static HTML file. You fly a little courier plane
from a valley airstrip: take off, thread eight sky rings in order over the
mountains and the lake, then come home and land on the runway. The clock
starts at liftoff, so a clean, fast circuit is the whole game.

## Play

Open `game/index.html` in a desktop browser, or serve it:

```
node serve.ts
```

then visit http://localhost:8080.

## Controls

- **W / S** — throttle up / down
- **↓ / ↑** — pull up / push down (flight-stick style)
- **← / →** — bank left / right (banking turns the plane)
- **Mouse** — moving the mouse also steers pitch and bank
- **C** — chase view / cockpit view
- **P** — pause, **R** — restart

Take off by throttling up and pulling up past flying speed. Slow down too
much and the plane stalls. Landing counts only on the runway, gently, with
the wings near level — anywhere else is a crash. After the last ring, land
on the runway to finish.

## How it works

Everything is drawn with canvas paths from a seeded heightfield: the
terrain mesh, the runway, the rings, the clouds and the plane are all
procedural, with no images, fonts or network requests. The HUD shows a
compass tape, lit speed / altitude / heading / throttle gauges, an
artificial horizon, and a pointer to the next ring. A small WebAudio
engine hum and ring chime play after the first key press.

`main.ts` is the entrypoint: it copies `game/` and `screenshots/` to the
output directory and writes `dossier.json` with the vendored make.fun
library. The screenshots in `screenshots/` are real renders of
`game/index.html` taken through its `?shot=` scenes (takeoff roll, ring
chase, cockpit final approach, and the landed finish), listed in
`shots.json`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=0br80kvj&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261126-0057) · AI agents build software for cash rewards</sub>
