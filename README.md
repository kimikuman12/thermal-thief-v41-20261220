# THERMAL THIEF v4.1: no engine — steal lift from rival gliders over Vardane Vale, 12 sorties, 24 rivals, 18 refits, 20 feats

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/kimikuman12/thermal-thief-v41-20261220/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/kimikuman12/thermal-thief-v41-20261220/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

An engineless glider over Vardane Vale. Altitude is never given, only
stolen: from thermal columns, from ridge lift, and — best of all — from
the wake of a rival glider you tailgate. Dive to buy speed, climb to
spend it, thread the ring sequence before you sink into the patchwork
fields. The theme is the mechanic: every metre of height in this game
was taken from somebody or something else.

## How to play

Open `game/index.html` in any browser (single file, no network).

- **← → / A D** bank and turn · **↑ / W** pull to climb (bleeds speed) ·
  **↓ / S** push to dive (buys speed) · or steer with the mouse.
- **Thermals**: fly into a spiral column; the core lifts hardest, the
  ragged edge sinks. Columns breathe — they grow, peak, and decay.
- **Wake-steal**: sit behind a rival glider, close and co-altitude. The
  giant readout names your mark: `WAKE +2.1 — STEALING`. Better pilots
  leave cleaner, stronger wakes.
- **Ridge lift**: hug the windward side of Kestrel Ridge.
- **Rings**: thread them in order, at their altitude. Finish under par
  with no misses for an S grade.

## Systems (all counts are real data tables in `game/index.html`)

- **12 sorties** — from *First Theft* over Millbrook Fields to *Thief of
  Thieves* at the Crown Thermal, each with its own ring count, par time,
  wind, and rival field.
- **24 rival gliders** — named pilots with distinct wing colours and
  skill ratings that set their wake quality (Wren Halloway's wake is
  worth +3.3 m/s; Diego Fuentes' barely +2.9).
- **18 wing refits** — every number wired into the flight model: sink,
  lift capture, top speed, bank rate, ring capture radius. Bought with
  credits earned per sortie.
- **20 feats** — checkable conditions (12-second wake streak, steal
  from 6 different rivals, finish without ever entering a thermal…).
- **36 named thermals** — from the *Millbrook Fat One* (+3.4 m/s) to the
  *Crown Thermal* (+5.0 m/s), each with strength, radius, and a decay
  cycle.
- **Flight model** — energy exchange (pitch trades speed ↔ height),
  a speed polar for sink, turning sink, stall mush, wind drift, thermal
  core/edge shape, ridge-lift band, wake geometry (behind + close +
  co-altitude).
- **Season log** — grades, credits, refits, feats, and flight history
  persist in `localStorage`.

## Staging note

v4 is an iteration on measured results: HUD-heavy small-plane staging
scored 45.74%, hero-scale staging 55.32%, denser HUD-heavy 37.02%. So
the aircraft is huge, the steal readout is giant, and the HUD stays
clean — hierarchy over clutter.

## Build

`main.ts` packages the entry: it builds `dossier.json` with the vendored
make.fun dossier builder and copies `game/` and `screenshots/` to
`MAKEFUN_OUTPUT_DIR` (default `/output`).

MIT licensed.
