# TEST 338: Auto Level Up's Recommended lists, Auto ruling 1 (app 7f7dba5)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `2263ccaa`, `media/screens/test-338/7f7dba5/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 337 ACCEPTED, with rulings. 2. TEST 338 GO. The order is logged in HANDOFF `d19e1a0`.

**Result: all six steps PASS at 1920 and 1366. No new defect. Three observations.**

## Steps

| Step | 1920 | 1366 |
|---|---|---|
| 1 Smuggler 4 to 5, Auto against by hand | PASS (SA1, SH1) | PASS (SA2, SH2) |
| 2 Consular 5 to 6, Auto against by hand | PASS (CA1, CH1) | PASS (CA2, CH2) |
| 3 Light, dark and Neutral powers | PASS (AL1, AD1, AN1, AZ1, AH1) | PASS (AL2, AD2, AN2, AZ2, AH2) |
| 4 Every ranked feat held | PASS (Z1) | PASS (Z2) |
| 5 The wear gate on a companion's Equip | PASS (EA1) | PASS (EA2) |
| 6 The Force ceiling on a played level-up | PASS (F1) | PASS (F2) |

"The same log" below means the character events from `character.levelled` on, compared one by one by script (lvcmp338.py). Each pair started from the same pristine save.

**Step 1.** Vess, Smuggler 4, holding Blindside and none of the ranked feats. Auto shows the granted feats box (Improved and Master Killer's Instinct). After OK it takes the whole level: Skills, the feat Dueling and the attack Sniper Shot. By hand, Recommended offers Dueling and Sniper Shot too. The logs are the same, 16 events, at both sizes.

**Step 2.** Cato, Consular 5. Auto takes the feat Dueling, the power Stun Droid and the form Resilience, with no stop after the granted feats box. By hand with Recommended the picks are the same, and so are the logs, 15 events, at both sizes.

**Step 3.** Cato, Consular 5 to 6 by Auto. The two lists begin with the same ten powers, so Cato was given the ones a level 6 can hold.

| Alignment, moved by a talk | Power taken |
|---|---|
| 65, Leaning Light | Force Stun |
| 50, Neutral, no talk | Force Stun |
| 46, Neutral | Force Shock |
| 35, Leaning Dark | Force Shock |

The dark player's level by hand with Recommended (AH) gives the same log as Auto (AD), 15 events, at both sizes.

**Step 4.** Vess, Smuggler 4, with all ten ranked feats. After the granted feats box Auto stops on the hub, with Feats lit and "Level 5 needs your choice — feats". On the Feats page one feat is left to choose and Recommended is dimmed. After Back and Cancel the board says the line too, the sheet still says Smuggler 4 with both level-up buttons, and the save holds no new level.

**Step 5.** Vela, Consular 2, with Armor Proficiency: Light only. The helm's row is red. Clicking it brings up "You cannot equip this item. You don't have the prerequisites." OK does nothing, a double-click does nothing, the Head slot stays empty, the helm is still in the bag, and the save has no equip event. Vela then took level 3 in play and picked Armor Proficiency: Medium. The row is no longer red, OK puts the helm on, and CON goes from 14 to 16. It is still worn after Continue.

**Step 6.** Cato, Consular 5, one Force Shock in each of two fights, then level 6 by hand. The same at both sizes:

| Moment | Current | Ceiling | Maximum |
|---|---|---|---|
| start | 50 | 50 | 50 |
| after the first cast | 44 | 49 | 50 |
| after the second cast | 39 | 48 | 50 |
| after Accept | 39 | 55 | 57 |
| after Continue | 39 | 55 | 57 |

## Observations

1. **Gate wording.** The gate prints "ARCHIVE RED — 0 failed at 7f7dba5" for the nightly run of 2026-12-29 03:06. That run passed all 800 of its tests. Its stamp says `dirty: true`, which looks like the reason for the red. The FULL's archive part is green at the same commit.
2. **A companion's level-up page is half empty.** On Vela's page the portrait, name, vitality, defense and saves are blank (EA1-fe-d, EA2-fe-d). It was the same in TEST 336 (K1-l3), so it is not new.
3. **The refusal box says "Consciousness Helm has no effect: it needs the Armor Proficiency: Medium feat."** "Has no effect" is odd for an item that cannot be put on.

TEST 337's open defects showed up again and were not retested: the stop line is on the wooden frame, now also on the Class page after Back, and Vela went from 43/49 to 46/49 over a Continue with the helm on (Defect 2).

## Build

- **Heads**: app `7f7dba5`, Lodestar `d8accc2`, Loom `07ecc5e`, Shelf `959ccb8`, Atlas `a75f6f7`, Lens `e449221` as ordered. MAIN_WORK was at `f0dd8b62` and HANDOFF at `c6777b3`, which are TEST 337's own pushes on top of the ordered `44ede359` and `7f94801`.
- **Gate**: `gate.py --at 7f7dba5`, two runs, both **SENDABLE**: 6840 tests, 0 failed, 46m46s, run 2026-12-28 22:51. See observation 1 for ARCHIVE.
- **check_shelf** at Shelf 959ccb8: PASS, 42 rules files and 456 standard blueprints identical. tester-data's base-rules were synced to 959ccb8 before the first chargen.
- **pubspec.lock**: 62 resolved packages unchanged. The md5 changed from `9574b41c` to `15f00339`, because the build rewrites quote marks.
- **Run**: 29 app launches: 4 chargens and 25 case loads. endrun rc 0, all 29 dev logs present.
- **abscan**: 60 saves, 0 hits each (abscan338.txt).

## Fixtures

- **Real chargens**, two at each size: Cato (Consular, CON 10, WIS 10) and Vess (Smuggler).
- **Rooms** (AUTHORED copies of workbench-bed), 6 at each size, with an Elder whose replies move alignment, Practice Dummies with 1 vitality, a Veteran Dummy worth 3000 XP, a second area, "Annex", and Vela.
- **AUTHORED on the saves**: Vess's levels 2 to 4 and Cato's levels 2 to 5, with no picks for those levels; the XP for the waiting level; the ten feats of step 4; eight powers in step 3; Force Shock in step 6; the helm in step 5.
- **Played**: every level under test, all alignment changes, both casts, and Vela's level 3.
- Every load restored the pristine copy and checked its md5 first.

## Not covered

1. Auto on a companion. Vela's level was by hand, with Recommended for the power and the attack.
2. Classes other than Smuggler and Consular, and prestige classes.
3. A score that Auto would read inside the three-point margin at a band's edge.

## Misses

None in the results. E1 was a first look at the Equip page and is not counted as a result; EA1 is the full run.
