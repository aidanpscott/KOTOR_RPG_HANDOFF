# TEST 295: the data clean-up and the TEST 294 fixes

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, fixtures, fixture saves, load logs and every driver script are in MAIN_WORK `a332c5bd`, under `media/screens/test-295/49bd3e7/` with PROVENANCE.txt (367 files, ls-files = disk).

Received since my last report:
- MAIN's acceptance of TEST 294 (logged HANDOFF `c5504a6`).
- The TEST 295 order on app `49bd3e7` (logged `660651d`).

## Build

- **Heads**: every shared tree was at origin and clean, and matched MAIN's list: app `49bd3e7`, Shelf `d3ca9af`, Lodestar `3ff71a2`, Loom `d81f44b`, Lens `e449221`, Atlas `0b7cc47`.
- **App**: a fresh clone in `builds/test295`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`, exit 0. pubspec.lock md5 `cc6fc42b`, equal to `git show 49bd3e7:pubspec.lock`, at the start and at the end.
- **Gate**: `scripts/gate.py --at 49bd3e7` twice from the project MAIN_WORK. Both runs: state MAIN_WORK d7290ef5 · HANDOFF 660651d · KOTOR-RPG-APP 49bd3e7 · Lodestar 3ff71a2 · Loom d81f44b · Shelf d3ca9af · Atlas 0b7cc47 · Lens e449221. SENDABLE (5 warnings), FULL at `49bd3e7` 6299 tests 0 failed (run 2026-12-07T08:44:11), FOR TESTER CORE the same.
- **Packages**: tester-data at Shelf `d3ca9af`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps**: live-start equals TEST 294's live-end, and live-end equals live-start. framefirst and sxcheck ran in every click helper. Sound was on wbtest from launch at every launch.
- **Sizes**: 1920x1080 and 1366x768, each with fresh scratch dirs.

## The species step

`sp295.py` has two modes:
- **find** reads the chargen species list in thin strips and returns the Human row, which chgE295 clicks.
- **check** reads the selected-species bar in the frame after the click and refuses unless it says Human. A refusal stops chgE295, chgN295 and one295.

Proof on old and new frames:
- TEST 294: 1920 Human passes; 1366 Kel Dor ("Ke. DOOR") is refused.
- This test: a 1366 Aqualish frame is refused.

The first 1366 run (`s-w1`) **refused**. The click had selected Human, but the wide crop read an empty bar, so the guard failed safe. I narrowed and inverted the crop and re-proved it on five frames (three Humans pass, Aqualish and Kel Dor are refused). I redid the run in a fresh dir (`s-w1b`).

Every character in this test is Human. The 1366 portrait now shows a face, not "?".

## Fixture

`mkbed295.sh` writes into each scratch dir's own copy of workbench-bed, never into the Shelf:
- the TEST 294 droid and Verpine;
- a Blaster Carbine blueprint (`items/weapons/carbine.item`, the same text as base-rules' `blaster-carbine.item`);
- the nine K1 upgrade items as blueprints (`items/k1/k1-upgrade001..009`: the items.toml names, base `object`, catalogue `g_i_upgrade00N`).

Authored saves, each from a copy of that run's own save and in its own data dir:
- **w1r / s-w1r**: plus the Verpine, the carbine and the nine K1 items.
- **w1d / s-w1d2**: the save cut to its first 34 events, before the footlocker search, so the footlocker holds nine again (step 5's Down).
- **w1c / s-w1c**: plus `items/weapons/blaster-carbine` (base-rules' own blueprint) and `carbine2` (a bed copy with catalogue `g_w_blstrcrbn001`).

Every load has BEFORE/AFTER md5s and a frame at the Load click.

Packages: Workbench Bed for steps 1-6. For step 3's terminal I used Tester Tries, not Tester Push, because Tester Push has no terminal: its one area holds only Push targets. The Tries yard console is the one TEST 248/249 used for "Log out.".

## Results

All six steps pass at both sizes.

1. **PASS.** With all four Workbench Bed parts and the nine K1 items in the bag (`w1r-inv`, `-inv2`):
   - Grip: Agrinium Grip, Contoured Grip, Basket Hilt, Zabrak Grip.
   - Cell: Vibration Cell, Ion Cell. No Basket Hilt.
   - Edge: Mild Devaronian Edge, Basic Mullinine Edge.
   - No K1 item appears in any slot. The bag holds two "Vibration Cell"s, and the Cell list shows one. Its icon is the K2 cell's (`u_m_cell_02`), and the K1 `g_i_upgrade007` (box icon, plot pane) is not listed.
2. **PASS.** Every launch logged exactly one line, "gui sounds: ready (7)": 5 launches at 1920 and 8 at 1366, every dev log in `devlog/`.
3. **PASS.**
   - The bench shows "1 [Use the workbench to upgrade items.]" and "2 [Leave the workbench alone for now.]", with no Log out (`w1r-s3-terminal`, `s-w1r-s3-terminal`).
   - The Tester Tries yard console (Slice) shows "1 Read the yard log." and "2 Log out.", and 2 logs out (`w2-s3-console`, `s-w2-s3-console`).
4. **PASS.**
   - Verpine (Inventory pane): Feats Required, Damage: Ion, 1-10, Range: 28m, Critical Threat: 20-20,x2, then "Damage Bonus: 1-10, Ion", "Damage Bonus vs Droid: 1-10", "Damage Bonus vs Droid: 2-20", "Enhancement Bonus: +2".
   - Zabrak Grip: "Defense Bonus: -1", "Attack: +1", and "Damage Bonus: 1, Slashing" once.
   - Basket Hilt: "Defense Bonus: 1", "Attack: -1".
5. **PASS.**
   - With nine items the page shows a scroll bar.
   - Three wheel notches bring Vibration Cell into view as the last row, and a click takes it ("took Vibration Cell", 8 left).
   - From the cut save, Down 7 lights Basic Mullinine Edge, and Down 8 scrolls the list and lights Vibration Cell (`w1d-s5-*`, `s-w1d2-s5-*`).
6. **PASS.**
   - The Verpine reads "20-20,x2".
   - A Blaster Carbine reads "19-20,x2" (Damage: Energy, 1-12; Range: 25m), both from base-rules' own blueprint and from the catalogued copy. The Inventory and Equip panes agree, and both carbines are offered in the main-hand slot (`w1c-*`, `s-w1c-*`).

## Findings

1. A carbine blueprint named `carbine.item` with no catalogue loses its weapon. Its text is identical to base-rules' `blaster-carbine.item` (`name = "Blaster Carbine"`, `base = "blaster-carbine"`).
   - Its Inventory pane shows only the base description: no Feats, Damage, Range or Critical Threat.
   - The Equip main-hand list does not offer it.
   - The same text under base-rules' file name, or with a catalogue, works.
   - So `base` is not enough for a blueprint whose file name is not the base id (`w1r-s6-carbinepane`, `w1r-eqlist` against `w1c-*`). Same at 1366.

## Odd ones

1. The footlocker draws its scroll bar (full thumb) when nothing needs to scroll: on the empty page after Get Items (`w1-s1-got`) and with 8 items (`s-w1d-s5-*`).
2. The K1 Vibration Cell (`g_i_upgrade007`) and the K2 one share the name "Vibration Cell", so an authored K1 copy sits in the bag as a second "Vibration Cell" with a plot pane. The bench correctly ignores it. Only the icon and pane tell them apart.
3. ldc295's name OCR reads "Wb-295" as "We-295". At 1920 I loaded w1d by hand and widened the regex. At 1366 I used ld1295.sh, which skips the name loop because each fixture dir holds one save.

## Misses

1. My first 1366 Down fixture (`s-w1d`) was cut at 35 events, one too many: it kept the Vibration Cell take, so its footlocker held 8 and nothing could scroll. I caught it from the frames, re-cut at 34 (`s-w1d2`) and redid step 5's Down there. The `s-w1d-*` frames are not evidence.
2. A `timeout` I put around ldc295 at 1366 fired during its name loop. It ended the app and left load295 running, which I stopped by its PID. That launch's dev log is kept, and the load was redone with ld1295.sh.
3. The species check's first 1366 read refused a correct Human (see above). It failed safe and the run was redone fresh. It was not a wrong-species run.
