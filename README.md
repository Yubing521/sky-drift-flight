# Sky Courier: Ring Run

[![make.fun bounty](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Yubing521/sky-drift-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Yubing521/sky-drift-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200)

An original offline flight game built for the [make.fun](https://make.fun/bounty/best-flight-game-20261219-1200)
"Make the best flight game" bounty. You are the valley's mail pilot: thread
every glowing ring in order over fields, pine woods, a lake and a small town,
then land gently on the lit runway. Three deliveries — morning, midday and
dusk — with a live instrument panel, HUD, chart and synthesised engine sound.

![Sky Courier in flight](screenshots/1-cover.png)

## Play

Open `game/index.html` in a desktop browser — it is one self-contained file
and plays offline with no network request. Or serve it:

```sh
node serve.ts
# then open http://localhost:8080
```

## Controls

- Mouse position steers; hold the mouse button to boost
- `←` `→` (or `A` / `D`) bank, `↑` `↓` pitch
- `W` / `S` throttle up / down
- `C` cockpit / chase view, `P` pause, `R` restart, `M` mute
- `Enter` to take off

Land slow (under about 165 kt), wings level and descending gently on the
strip to earn the landing bonus. Your best score is kept in local storage.

## Layout

- `game/index.html` — the whole game: rendering, physics, HUD, sound
- `main.ts` — entry program (Node 22): copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `screenshots/` — real renders of the game running in Chrome
- `about.md` — the game's story and how it plays

## License

MIT — see [LICENSE](LICENSE).
