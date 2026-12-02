# Pocket Arcade for Pebble

Six native games for every Pebble with a native build: Pebble
Time 2 and Round 2, Pebble Time and Time Steel, Pebble 2, Pebble 2 Duo and
Pebble Time Round. Each is a separate app with buttons, touch on Time 2 and
Round 2, a pause menu, and saved progress. Version 0.4.0 draws each game for
144×168 rectangles and the 180×180 round screen and adds black-and-white cues.
Pocket Artillery and Space Salvage 0.4.0 are published; the other four are
staged.

[Open the install page](release/index.html) ·
[Current store status](store/0.4.0/README.md)

| Game | Objective | Session | Rules and controls |
| --- | --- | --- | --- |
| [Space Salvage](release/space-salvage/0.4.0/space-salvage-0.4.0.pbw) | Bank five crates, then reach the exit with hull remaining | 150-second limit | [Guide](games/space-salvage/README.md) |
| [Pocket Artillery](release/pocket-artillery/0.4.0/pocket-artillery-0.4.0.pbw) | Destroy the opposing tank across destructible terrain | A few minutes; no aiming timer | [Guide](games/pocket-artillery/README.md) |
| [Dungeon Pinball](release/dungeon-pinball/0.4.0/dungeon-pinball-0.4.0.pbw) | Defeat three chambers of skull targets and bosses with three balls | About 1–3 minutes | [Guide](games/dungeon-pinball/README.md) |
| [Train Dispatcher](release/train-dispatcher/0.4.0/train-dispatcher-0.4.0.pbw) | Deliver 18 trains before three mistakes | About two minutes | [Guide](games/train-dispatcher/README.md) |
| [Pocket Ecosystem](release/pocket-ecosystem/0.4.0/pocket-ecosystem-0.4.0.pbw) | Maintain plants, grazers, hunters, and water for 60 consecutive seconds | Continues after the balance milestone | [Guide](games/pocket-ecosystem/README.md) |
| [One-Screen Tactics](release/one-screen-tactics/0.4.0/one-screen-tactics-0.4.0.pbw) | Keep yourself and the beacon alive through five enemy turns | Five turns; no timer | [Guide](games/one-screen-tactics/README.md) |

## Installation and saves

Open a PBW with the Pebble phone app to install it on the connected watch. The
0.4.0 packages support Time 2 (Emery), Round 2 (Gabbro), Time and Time Steel
(Basalt), Time Round (Chalk), Pebble 2 (Diorite), and Pebble 2 Duo (Flint).
Touch requires firmware 4.33.2 or later on
Time 2 and Round 2; buttons work everywhere, and each game's native suite
finishes a round with buttons alone on the watches without touch.

Back pauses and opens Resume, Restart, How to play, About, and Save and exit. Restart
asks before replacing an unfinished game. Finished rounds show their outcome
and totals, then one Select press or a tap on the replay row starts again.
A held button or continuing drag cannot dismiss a new result. Launching again
resumes the game, including a finished result. Timed play
saves roughly every ten seconds and at important transitions; an unexpected
interruption may lose the last few seconds. The game stays paused while the app is closed.
Saves use two checksum-verified snapshots, retaining the preceding intact copy
if a write is interrupted.

## About and game choice

About shows a small portrait of the author and the installed app version. Tap, Select,
or Back returns to the same pause-menu row. Gameplay stays paused.

Pocket Artillery is the preferred artillery game in this collection. Crosswind
remains a separate legacy app with its own identity and saved games.

## Readability

The 0.3.1 playfields fill more of each watch: 8% larger on Time 2 and 15–25%
larger on Round 2, with per-game limits to keep required targets visible.
Body text and menu actions use 24-pixel bold fonts. Compact counters and board
labels use an 18-pixel bold minimum; short titles can use 28 pixels. Selected
controls use white fills with black text, and important shapes have bright
outlines. Game rules, saved progress and controls are retained.

## Source and verification

Install Pebble SDK 4.33.1 and pebble-tool, then run:

```sh
python3 tools/build.py pocket-artillery
sh tests/core.sh
sh tests/fuzz.sh
```

Substitute another game directory name to build it. Each release also includes a
standalone source ZIP that builds with `pebble build` after extraction. Native
input tests are in `tests/native_*.py`; run them using pebble-tool's Python
environment. They install the PBW, operate buttons and emulated touch, capture
screenshots, and record the installed PBW's SHA-256. Diagnostics are read-only;
there is no gameplay command backdoor.

Release folders contain PBWs, source ZIPs, rules, screenshots, native target
reports, and checksum manifests. The 0.4.0 packages have reports for all six
targets. `release/validation/` holds core results,
randomized invariant results, and independent source rebuild reports.
`PLAN.md` records the historical acceptance checklist.

To refresh the 0.4.0 install page and create a local bundle, run:

```sh
python3 tools/catalog.py
```

The bundle is written to `build/pocket-arcade-0.4.0.zip`. Release archives and raw
logs generated locally are ignored by Git; existing versioned downloads remain
in the repository until release assets are relocated.

Emulator checks do not replace physical-watch testing.
[Pocket Artillery](https://apps.repebble.com/f3f15b3aa8e84a9ba94799c2) and
[Space Salvage](https://apps.repebble.com/68aa4add5dd34617aa03fab8) are in the
Pebble Appstore; the other four install from the PBW files in `release/`. Store media and listing records
are in [store/](store/). Earlier drafts and packages are retained.

Code is MIT licensed; see [LICENSE](LICENSE).

## Related

- [Pebble collection](https://ambient-time.com/watch/pebble/)
