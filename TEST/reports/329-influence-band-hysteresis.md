# TEST 329: influence band hysteresis (I3) (app 59587f8)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `ddfd4181`, `media/screens/test-329/59587f8/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: TEST 327 and 328 accepted with rulings, and this order (logged in HANDOFF `3b9ca60`).

**Result: steps 1 to 6 and 8 PASS at both sizes. Step 7 is reported without a verdict, as ordered: Heed acts both in a fight and with the party locked. One finding outside the order: a fight effect on the player's own line starts no fight (F1).**

## Build

- **Heads**: app `59587f8`, Lodestar `e651c0c`, Loom `90e1616`, MAIN_WORK `8155b024`, HANDOFF `3b9ca60`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`.
- **Gate**: `gate.py --at 59587f8`, two runs, both **SENDABLE, 7 warnings**: 6717 tests, 0 failed, 28m56s, run 2026-12-26 20:10.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced first.
- **pubspec.lock**: my md5 check fails on it after the build, as in TEST 328.
- **Run**: 24 launches (2 chargens, 22 loads). endrun rc 0, all 24 dev logs present.
- **abscan**: 24 live and pristine saves, 0 hits each (abscan329.txt).

## Fixtures

- **Real chargens**: Gavra (Jedi Guardian, Workbench Bed), one at each size (md5 `9c8568ce`, `2ee932cb`).
- **Room** (AUTHORED copy of workbench-bed): Vela joins at influence 50. An Elder's replies shift Vela's influence by `companion.influence-shifted` with a raw `by`. A Gauge has one ungated reply and four gated ones: band confidant, greater 74, band bonded, band hostile.
- Every load restored the pristine copy and checked its md5 first. The step 6 relaunch loads the save made in play at raw 74.

## Results (gates and scores read from frames, events from the saved log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Confidant, in at 75, out at 72 | PASS | PASS |
| 2 | Bonded, in at 90, out at 87 | PASS | PASS |
| 3 | Hostile, in at 24, out at 27 | PASS | PASS |
| 4 | Heed reads raw | PASS | PASS |
| 5 | Drift reads raw | PASS | PASS |
| 6 | Save and reload keeps the band | PASS | PASS |
| 7 | Heed in a fight, and with the party locked | reported below | same |
| 8 | Dismiss, then Heed | PASS | PASS |

**Steps 1 to 3.** Which gated replies the Gauge showed. Both sizes agree.

| Step | Raw influence | Band reply | greater 74 | Frame |
|---|---|---|---|---|
| 1 | 74 (by +24) | none | no | A g74up |
| 1 | 75 | confidant | yes | A g75 |
| 1 | 74 (by -1) | confidant | no | A g74down |
| 1 | 72 (by -2) | none | no | A g72 |
| 1 | 74 (by +2) | none | no | A g74again |
| 1 | 75 | confidant | yes | A g75again |
| 2 | 90 | bonded | yes | B g90 |
| 2 | 88 | bonded | yes | B g88 |
| 2 | 87 | confidant | yes | B g87 |
| 3 | 24 | hostile | no | C g24 |
| 3 | 26 | hostile | no | C g26 |
| 3 | 27 | none | no | C g27 |

**Step 4.** Raw 74 after 75, while the band reply still shows: "Vela is not close enough to you to sway you." Gavra stays at 65 and no event is written (A heed, s1, A q-events).

**Step 5.** One session's drift, Gavra at 65, Vela starting at 50:

| Raw influence | Vela after Continue | Frame |
|---|---|---|
| 69, after 70 | 51 (1 point) | D c1 |
| 70 (my control) | 52 (2 points) | D0 c1 |

**Step 6.** At raw 74 after 75 the band reply still shows after save, exit and Continue (A gcont), and after closing the app and loading the save in a new one (P grel). greater 74 stays hidden.

**Step 7, no verdict.** Influence 75, Gavra 65, Vela 50.

| | Party locked (E) | In a fight (J) |
|---|---|---|
| Party Selection opens | yes | yes, on Gavra's turn |
| Remove | greyed, "You are unable to change your party at this time." | the same |
| Select Behavior and Heed | offered | offered |
| Heed | acts, 65 to 64, event saved | acts, 65 to 64, event saved |
| Second press | not tried | "You have already heeded Vela this session." |
| Cost in the fight | | no action or turn used |
| Points Gained box after OK | yes | not while the fight is on |

I did not check whether the box comes once the fight is over.

**Step 8.** Right-click Vela's token, Dismiss: "Vela has left the party." and the token goes (S menu, gone). Heed on the row: "Vela is not travelling with you." Gavra stays at 65 (S heed, s1). The log holds `party.left` by the player and nothing from Heed.

## Finding (not part of the order)

- **F1. `encounter.began` on a player's line that ends the conversation starts no fight.** The panel closes with "the conversation is over", no round begins, and the save holds only the choice (K act-fight, after, both sizes).
  - DIALOGUE-FORMAT-01 section 5 says the effect is legal on any node, and a player's line is a node.
  - On an NPC line it works (J). Loom's wizard puts the effect on the NPC's answer, so a conversation made that way should be safe. A hand-written one can hit this.
  - Probable cause, from the code: in `play_screen.dart` (about lines 10455 to 10475) the reply path calls `_endTalk()` before `_maybeFight(next)`. By then `_talkingTo` is cleared, so there is nobody to fight.
  - Either the app starts the fight, or the format forbids it there and Loom warns. That is MAIN's call.

## Not covered

1. The damped bands' other edges (for example, falling straight from Bonded past 72, or rising from Hostile past Neutral in one shift).
2. Heed on another combatant's turn.
3. The nine findings of TEST 327 and 328, which wait for Coder's push.

## Misses

1. I reused tag F1 while its app was still open. The load was refused and the clicks went into the old game, so F1 proves nothing. J replaces it, and the script now stops on a used tag or a failed load. Only F1's text logs are in the media.
2. My first fight fixture put the effect on the player's line and got no fight. That became F1, and J uses the NPC line.
3. G1, my first try at step 8, stopped at the menu. S replaces it.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock was held at 23:07 by Coder's FULL: PID 3591133 (`one_at_a_time.sh flutter test`), parent 3591131, cwd /mnt/games2/ai-work/kotor-coder/t307/KOTOR-RPG-APP. I left it alone.
