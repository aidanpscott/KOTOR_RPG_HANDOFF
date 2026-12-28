# TEST 335: a companion's held Force pool (app 1bafb24)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `5e8a4fb5`, `media/screens/test-335/1bafb24/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: nothing new. The order is logged in HANDOFF `aaa3b94`.

**Result: both steps PASS at 1920 and 1366, with three ways of raising the maximum. A fight's start no longer refills a companion, so TEST 334's R1 is fixed.**

## Results (read from frames and from the saved event log)

Vela, Jedi Consular 6, casts nothing. Every row was done in turn, in this order, and every figure is from Vela's own sheet. The same at both sizes.

| Moment | Dark mastery, +30 (K) | Light mastery, +3 WIS (L) | +2 WIS belt (J, JJ) |
|---|---|---|---|
| before | 45/45 | 45/45 | 45/45 |
| maximum raised (**the noted figure**) | 45/75 | 45/51 | 45/51 |
| in a fight | 45/75 | 45/51 | 45/51 |
| after the fight | 45/75 | 45/51 | 45/51 |
| in another area | 45/75 | 45/51 | 45/51 |
| back in the first area | 45/75 | 45/51 | 45/51 |
| save, quit, Continue | 45/75 | 45/51 | 45/51 |
| quick save, a step, quick load | 45/75 | 45/51 | 45/51 |
| control: rest | 75/75 | 51/51 | 51/51 |
| Continue after the rest | 75/75 | 51/51 | 51/51 |
| bond lost (87), or belt off | 45/45 | 45/45 | 45/45 |

- The readout on Vela's turn in the fight agrees with the sheet: "force 45 of 75" (K), "force 45 of 51" (L).
- Mastery raises the maximum when influence goes from 50 to 90 in a talk. The belt was put on from Vela's page of Equip, at influence 50, with no bond.

## Build

- **Heads**: app `1bafb24`, Shelf `c880590`, Lodestar `12ed8cf`, Loom `a9eee9f`, Lens `e449221`, Atlas `0b7cc47`. MAIN_WORK `0e8bf5a4` and HANDOFF `88fbb02`, plus my own TEST 333 and 334 commits.
- **Gate**: `gate.py --at 1bafb24`, two runs, both **SENDABLE**: 6801 tests, 0 failed, 35m13s, run 2026-12-27 19:54. Both also print "ARCHIVE RED, 2 failed at e3b9657, run 2026-12-27 21:29". That commit is not at origin; ARCHIVE is green at 1bafb24.
- **check_shelf** at Shelf c880590: PASS, 42 rules files and 456 standard blueprints identical. tester-data's base-rules equal c880590.
- **pubspec.lock**: 62 resolved packages unchanged, Lodestar at `12ed8cf`, md5 unchanged (`68081b50`).
- **Run**: 10 app launches, 8 of them loads of a case. endrun rc 0, all 10 dev logs present.
- **abscan**: 37 saves, 0 hits each (abscan335.txt).

## Fixtures

- **Real chargens**, one at each size: Cato, Jedi Consular 1 (md5 `320a1acd`, `f99ae111`). Attributes set by hand: STR 16, DEX 10, CON 10, INT 14, WIS 10, CHA 15.
- **Rooms** (AUTHORED copies of workbench-bed): Vela, who joins on entry, AUTHORED at alignment 10 (K), 90 (L) and 50 (J); an Elder whose replies shift Vela's influence; a Practice Dummy with 1 vitality for the fight; a second area, "Annex", behind a door.
- **Belt** (J): an AUTHORED `item.acquired` for `a_belt_30`.
- Every load restored the pristine copy and checked its md5 first.

## Not covered

1. The maximum raised by a companion's level. The order asks for one of three ways; I did the other two.
2. A companion who has cast something first.
3. The dark recovery across a reload, as told.

## Misses

1. J1 is void: a help box came up late and stayed over the sheets. JJ1 replaces it.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock was held at 23:21 by a full test run of Coder's: PID 783201 (`one_at_a_time.sh flutter test -j 3 test test_archive`, in kotor-coder/t307/KOTOR-RPG-APP), parent 783199. I left it alone.
