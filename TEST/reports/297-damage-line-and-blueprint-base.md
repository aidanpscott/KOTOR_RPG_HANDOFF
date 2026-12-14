# TEST 297: the damage line and the blueprint base

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, dev logs, fixtures, the blueprint files, fixture saves, load logs and the driver scripts are in MAIN_WORK `98e939d1`, under `media/screens/test-297/eca010d/` (see PROVENANCE.txt there).

Received since my last report:
- MAIN's acceptance of TEST 296, with the standing rule of a fresh dir for every fight (logged HANDOFF `8a0fb3b`).
- The TEST 297 order on app `eca010d` (logged `8a0fb3b`).

## Build

- **Heads**: the shared HANDOFF and MAIN_WORK were at origin and clean before the start and again at the end. MAIN's MAIN_WORK `fbcc7cfa` and HANDOFF `c24505c` are ancestors of the gated heads; only my own TEST 296 commits sit on top. App `eca010d`, Shelf `38573c5`, Lodestar `4228a09`, Loom `9bd3755`, Lens `e449221`, Atlas `0b7cc47`.
- **App**: a fresh clone in `builds/test297`, built debug, exit 0. pubspec.lock OK at the start and at the end (setup.log).
- **Gate**: `scripts/gate.py --at eca010d` twice from the project MAIN_WORK. Both runs: state MAIN_WORK 7b95723d · HANDOFF 8a0fb3b · KOTOR-RPG-APP eca010d · Lodestar 4228a09 · Loom 9bd3755 · Shelf 38573c5 · Atlas 0b7cc47 · Lens e449221. Both SENDABLE (5 warnings); FULL at eca010d, 6309 tests, 0 failed (run 2026-12-13T09:55:42).
- **Packages**: tester-data at Shelf `38573c5`. check_shelf: 36 rules files and 166 standard blueprints, all identical.
- **Scripted first steps**: live-start equals live-end. framefirst and sxcheck ran in every click helper. Sound was on wbtest from launch at every launch: 24 dev logs, each with exactly one "gui sounds: ready (7)". The first of them (`061144.log`) is the TEST 296 app's last log, copied at my first relaunch.
- **Species**: Human at both sizes.
- **Sizes**: 1920x1080 (`w1*`, `k1*`) and 1366x768 (`s-w1*`, `s-k1*`). Every fight has its own fresh dir.

## Fixture

All scratch copies; the Shelf is untouched. Every md5 is in `fixtures.txt`.

**File names no longer need the base id.** Every fixture file is named for its item (carbine, verpine, echani, zhaboka, zaalbar, ludo, resist-belt, flat-blade), not for its base type. The bag, the panes and the fights read them through their `[item] base`.

- **Droid**: `mkbed297.sh` puts the hostile Test Droid (override 200) at (5,3) in the chargen dir's own Workbench Bed.
- **Items**: `fx297.sh` makes a new dir from the chargen dir's packages plus one save. It writes KIND's files into that dir's own Workbench Bed and adds one `item.acquired` each.
  - **C**: `carbine.item` and `blaster-carbine.item`, both byte-for-byte base-rules' `blaster-carbine.item` (md5 `441333ef`).
  - **E**: `verpine.item`, the Verpine (base ion-rifle, `w_brifle_29`, "1d10 + 1d10 ion + 1d10 vs droid + 2d10 vs droid").
  - **P**: nothing; the Soldier's own Short Sword.
  - **F**: `flat-blade.item` (base short-sword, no catalogue, damage "1d6 + 2"), an unnamed flat bonus for "bonus N". I added this after the first pass, because no other fixture weapon carried one.
  - **G**: `echani.item` (base vibroblade, `g_w_vbroshort03`, "1d10 + 2 cold"), plus the bed's own Zabrak Grip (Attack +1, slashing 1), which I fitted at the bench in-game.
  - **M**: `zhaboka.item` (base vibro-double-blade, `w_melee_28`, "2d8 + 1d8 slashing"). The droid's override goes from 200 to 999 so it outlives the crit hunt.
  - **R**: `zaalbar.item` (bowcaster, `g_w_bowcstr003`) and `ludo.item` (vibro-double-blade, `w_melee_x12`, "2d8 + 2 dark side"). The droid wears `resist-belt.item` (base belt, `[item.resists]` dark_side 1, energy 5) through `[equipment] belt` in its own toml.
- **Keycard (k1s, s-k1s)**: the Tester Strongroom chargen save plus `item.acquired items/misc/sith-keycard`, the package's own `sith-keycard.toml` (md5 `6023cc3c`).
- **Loads**: 18 loads, each with BEFORE and AFTER md5s that match and a frame at the Load click (loads.txt).

## Results

Each step passes at both sizes. All six sums in step 2 and steps 3–5 were checked by hand against the frames, not the OCR.

**Step 1: renamed blueprint. PASS.**
- The bag shows one Blaster Carbine row. Its pane reads: Weapon Proficiency Blaster Rifle, Damage: Energy, 1-12, Range: 25m, Critical Threat 19-20,x2.
- Equip lists two Blaster Carbine rows, and their panes are the same.
- The first row recorded `weapon_r_1 items/weapons/carbine`. The other recorded `items/weapons/blaster-carbine`. Same result at 1920 and 1366.

**Step 2: the damage line. PASS, except where the line ends (Finding 1).**
- **Verpine**, 1920: "rolled 16 — d20 15 + attack 1 + Dexterity 2 + enhancement 2 − point blank 4 · … — hit · damage 31 — 1d10 8 + ion 1d10 9 + vs droid 1d10 1 + vs droid 2d10 1+8 + enhancement 2 + Dexterity 2 · 169 left". Sums: 8+9+1+1+8+2+2 = 31; 200 − 31 = 169.
- **Verpine**, 1366: "damage 29 — 1d10 3 + ion 1d10 3 + vs droid 1d10 7 + vs droid 2d10 2+10 + enhancement 2 + Dexterity 2 · 171 left". Sums: 29; 200 − 29 = 171.
- **"+ weapon N" beside "+ enhancement N"**: no catalogue weapon has both ungated, so I used the Echani with the Zabrak Grip fitted.
  - 1920: "d20 15 + attack 1 + Strength 3 + weapon 1 + enhancement 2 − Power Attack 3" = 19.
  - 1366: "d20 8 + … = 12".
- **Flat bonus**:
  - 1920: "Flat Blade · rolled 19 — d20 15 + attack 1 + Strength 3 · … damage 12 — 1d6 6 + bonus 2 + Strength 4 · 188 left".
  - 1366: "damage 7 — 1d6 1 + bonus 2 + Strength 4 · 193 left".
- No bare number appears in any line, at either size.

**Step 3: Power Attack. PASS.**
- **Short Sword**:
  - 1920: "Power Attack · Short Sword · … − Power Attack 3 … damage 13 — 1d6 6 + Power Attack 1d6 3 + Strength 4 · 187 left".
  - 1366: "damage 10 — 1d6 1 + Power Attack 1d6 5 + Strength 4 · 190 left" (attack 2; attack 1 missed).
- **Echani with the grip**:
  - 1920: "damage 20 — 1d10 8 + cold 2 + enhancement 2 + slashing 1 + Power Attack 1d6 3 + Strength 4 · 180 left".
  - 1366: "damage 15 — 1d10 5 + cold 2 + enhancement 2 + slashing 1 + Power Attack 1d6 1 + Strength 4 · 185 left".
- All sums hold.

**Step 4: critical with massive dice. PASS.**
- 1920 (attack 8): "threat confirmed … damage 44 — 4d8 1+7+8+2 + slashing 2d8 7+3 + Strength 3×2 × 2 critical + massive 2d6 5+5 · 791 left". Sums: 18 + 10 + 6 + 10 = 44; 835 − 44 = 791. The off-hand then took 13 (791 → 778).
- 1366 (attack 4): "damage 36 — 4d8 3+3+2+2 + slashing 2d8 8+1 + Strength 3×2 × 2 critical + massive 2d6 5+6 · 891 left". Sums: 10 + 9 + 6 + 11 = 36; 927 − 36 = 891. The off-hand took 23 (891 → 868).

**Step 5: resistance. PASS, including dark side against dark side.**
- **Bowcaster** (energy against 5):
  - 1920: "damage 10 — 1d10 8 + Dexterity 2 · resists energy 5 · 195 left", so it dropped 5.
  - 1366: the first hit was "damage 5 … resists energy 5 · 200 left" (a 0 drop). The next was "damage 9 — 1d10 7 + Dexterity 2 · resists energy 5 · 196 left", so it dropped 4.
- **Ludo Kressh's War Sword** (dark side against dark side 1):
  - 1920: main hand 14, dropped 13 (200 → 187); off-hand 10, dropped 9 (→ 178).
  - 1366: main hand 15, dropped 14 (→ 186); off-hand 16, dropped 15 (→ 171).

**Step 6: the Strongroom. PASS.** The Sith Keycard is listed under Misc and under Quests at both sizes (frames `*-inv-misc`, `*-inv-quests`).

## Findings

1. **The damage line does not end with "+ enhancement N".** Enhancement is always named on its own, but the line goes on after it. On the Verpine, "+ enhancement 2 + Dexterity 2" follows the dice. On the Echani, enhancement is followed by the grip's slashing, Power Attack and Strength. If the order meant enhancement to come last, the line breaks it on every hit that also adds an ability modifier.
2. **The pane hides an unnamed flat bonus.** The Flat Blade ("1d6 + 2") pane reads "Damage: Physical, 1-6", with no bonus line. The fight adds "bonus 2". The Echani's named "2 cold" does show on its pane, as "Damage Bonus: 2, Cold".

## Odd ones

- No catalogue weapon carries both AttackBonus and Enhancement ungated. "+ weapon N" beside "+ enhancement N" can only be seen through an upgrade, as here with the Zabrak Grip.
- Every ranged hit ends "· a shot uses Dexterity, not Strength", at both sizes.
- One-handed blades get Strength 4 on damage from Strength 3. This applies to the Short Sword and the Flat Blade, and was seen before.
- Each save gives the same fight seed every time: 590953865 for every 1920 Bed fight and 1593355175 for every 1366 one. Each fight is still one sample.

## Misses

- **"bonus N"** went untested in my first pass. I added fixture F and ran it at both sizes before filing.
- **The 1366 bowcaster's first hit** dropped 0 (damage 5 against resist 5). I took a second hit to get a non-zero drop.
- **The 1366 Equip help box** swallowed my first slot and row clicks on s-w1c. I cleared it and redid them. The retry frames overwrote the blocked ones.
- **The s-k1s fixture line** was first logged with an empty blueprint md5, because the keycard is a `.toml`, not a `.item`. I fixed the line in fixtures.txt to read `6023cc3c`.
- **Clicked by hand**: the bench, the carbine Equip check, the Power Attack arming and the keycard filters were clicked by hand at both sizes, not scripted.
