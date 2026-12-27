# TEST 332: alignment mastery for the player, one scrollbar (app 9fa3419)

Real game on my Xvfb `:2`. This report is text only. Frames, logs, dev logs, saves and scripts are in MAIN_WORK `47d003be`, `media/screens/test-332/9fa3419/`. Frame names are given in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: TEST 331 accepted with its rulings, and one step added to this order (logged in HANDOFF `5f0bb35`; the order itself in `6b0691a`).

**Result: steps 2 to 8 and the added step PASS at 1920 and 1366. Step 1 passes except its Force pool (F1).**

## Finding

**F1. The maximum Force does not follow the Wisdom bonus until the next load.** The class's pool uses Wisdom, so it should.

| Cato, Consular 1 | WIS | Force on the sheet | Frames |
|---|---|---|---|
| before | 10 | 22/22 | A s0 |
| Deep Light reached | 13 | **22/22**, should be 23 at most | A s1 |
| after save, exit, Continue | 13 | 22/23 | A s2 |
| 83, bonus lost | 10 | **22/23**, should be 22 at most | A s5 |
| after save, exit, Continue | 10 | 22/22 | A s6 |

- The same at both sizes.
- **A worn item does it too.** With the +2 Wisdom belt alone WIS reads 12 and Force stays 22/22. With belt and mastery WIS reads 15 and Force stays 22/22, then 22/24 after Continue (U s1, s2, s3). So the gap is older than mastery.
- **Cause, read in the code, not proved by a change**: the pool is worked out in `_deriveForcePool` (`lib/play/play_screen.dart` 4999), which is called when the area opens (7310) and at a level-up (5111). `_syncMastery` moves vitality when Constitution changes, and nothing does the same for Force when Wisdom or Charisma changes.

## Build

- **Heads**: app `9fa3419`, Lodestar `9c56b7b`, Loom `20c78f6`, MAIN_WORK `ba639e06`, HANDOFF `27b571c`, Shelf `623855e`, Lens `e449221`, Atlas `0b7cc47`. My clones were at the latest origin of each. MAIN_WORK and HANDOFF had only my own TEST 331 commits on top.
- **Gate**: `gate.py --at 9fa3419`, two runs, both **SENDABLE, 7 warnings**: 6759 tests, 0 failed, 28m53s, run 2026-12-27 11:10.
- **check_shelf** at Shelf 623855e: PASS, 42 rules files and 456 standard blueprints identical. tester-data was synced to 623855e.
- **pubspec.lock**: 62 resolved packages unchanged, Lodestar at `9c56b7b`. The file's md5 did not change.
- **Run**: 30 app launches (6 for chargens, 24 loads). endrun rc 0, all 30 dev logs present.
- **abscan**: 113 saves (pristine, live and kept copies), 0 hits each (abscan332.txt).

## Fixtures

- **Real chargens**, one of each at each size: Cato (Jedi Consular 1; md5 `eb3b0a55`, `547a5fa0`) and Senna (Jedi Sentinel 1; `967b90d2`, `e642a1d3`). Attributes set by hand: STR 16, DEX 10, CON 10, INT 14, WIS 10, CHA 15.
- **Room** (AUTHORED copy of workbench-bed): an Elder whose replies each carry one `character.alignment-shifted`: light 5, 5, 3, 2 and 1, dark 2 and 1. A second room has dark 5, 5, 3 and 2.
- **Level 4** (step 4): three AUTHORED `character.levelled` events on Senna's real level-1 save. The level-ups were not played, so their skill, feat and attribute choices are not taken.
- **Belt** (step 6): an AUTHORED `item.acquired` for K2's Jal Shey Mentor Belt (`a_belt_30`, Wisdom +2), put on through Equip.
- **Lists** (step 7): 50 AUTHORED alignment events for the Messages Log, 33 AUTHORED items for the Inventory, and 18 real saves made through Save Game for the Load Game list.
- Every load restored the pristine copy and checked its md5 first.

## Results (read from frames and from the saved event log)

| Step | What | 1920 | 1366 |
|---|---|---|---|
| 1 | Deep Light, Consular | PASS, **Force pool FAILS (F1)** | the same |
| 2 | Control at 85 | PASS | PASS |
| 3 | Damped band across sessions | PASS | PASS |
| 4 | Sentinel 4, CON and vitality | PASS | PASS |
| 5 | Deep Dark | PASS | PASS |
| 6 | With a worn bonus | PASS | PASS |
| 7 | One scrollbar | PASS | PASS, with the added step |
| 8 | Full-party join | PASS | PASS |

1. **Deep Light** (A, R). Deep Light (86), WIS 13 (+1), orange "Light Mastery: +3 WIS". Will +2 to +3. Alertness and Medicine, both Wisdom skills: bonus 0 to +1, total 4 to 5. Force: see F1.
2. **Control** (M). Committed Light (85), WIS 10, Will +2, no line.
3. **Damped band** (A).

   | Point | Alignment | WIS | Line |
   |---|---|---|---|
   | after save, exit, Continue | Deep Light (86) | 13 | shown |
   | dark tier 2 | Deep Light (84) | 13 | shown |
   | after save, exit, Continue | Deep Light (84) | 13 | shown |
   | dark tier 1 | Committed Light (83) | 10 | gone |
   | after save, exit, Continue | Committed Light (83) | 10 | gone |

4. **Sentinel 4** (S at 85, F at 86). At 85: CON 10, vitality 23/23, Fortitude +4, no line. At 86: CON 13, vitality 27/27, Fortitude +5, "Light Mastery: +3 CON".
5. **Deep Dark (14)**.
   - Sentinel (T): DEX 10 to 13, "Dark Mastery: +3 DEX", Defense 13 to 14 on the sheet and on Equip, Reflex +2 to +3.
   - Consular (K): WIS 10, every other number unchanged, no line.
6. **Worn bonus** (U). Belt alone WIS 12 (+1), Will +3; belt and mastery WIS 15 (+2), Will +4. The same after Continue.
7. **Scrollbar** (G, V1, Y2). Messages Log, Inventory and Load Game list, scrolled with the wheel, 14 frames of each at each size: only the teal bar. I also counted the grey bar's pixels (grey332.py, counts in grey332.txt): none in all 84 frames, while the same count finds it in five of TEST 331's frames, at both sizes.
8. **Full-party join** (P). With Atton, Rook and Mira in the party, Vela's join opens Party Selection by itself on the first row, Atton. Vela is the fourth row, waiting.

## Observations, no fault claimed

1. The order puts the mastery line "under the name". It stands at the top left, under the page title "Character" and above the portrait, which is where K2's own file has it (`LBL_FORCEMASTERY`, left 64, top 105). The character's name is at the bottom of the page.
2. The line shows on the Stats tab only, not on Character Info, where the alignment is.
3. The Awareness skill runs on Intelligence here, so mastery does not move it.

## Not covered

1. A fight with mastery held (attacks, saves and powers rolled from the raised score).
2. The Guardian line's +3 STR and the prestige classes. The order has no step for them.
3. A level 4 reached by real level-ups.

## Misses

1. The first two chargens stopped at Attributes: I left points unspent and the app refuses that. Both were replaced before any step.
2. B1 left the "Light Side Points Gained" box open over the sheet. M1 replaces it.
3. W1 clicked beside the belt's row. U1 replaces it.
4. A1 read Awareness as a Wisdom skill. R1 reads Alertness and Medicine instead.
5. For the Load Game list I first copied save files, which the list counts as other characters (G1, G2). V1 has real saves. V2 made none, because my loop ran without the window size. Y2 replaces it.

## Machine

- After the run no app, flutter, dart or Xvfb process of mine is left, apart from the two display units (tester-xvfb2, tester-xsettings2).
- /tmp/kotor-dart.lock was held at 13:20 and 13:25 by Coder's mutation run: PID 236584, then 243820 (`one_at_a_time.sh flutter test`, in kotor-coder/t307/KOTOR-RPG-APP), parent 217079 (`mut.py`). I left it alone.
