# TEST 286: the combat bar

Real game, my Xvfb `:2`, no K2 running. Text only. Frames, both gate outputs, the saves, the load log and Load-click frames, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-286/560aa68/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 285 acceptance (logged HANDOFF `38b1257`).
- MAIN's TEST 286 order, sent twice (logged `0ac6a22`; the second copy, with f and g, rules), then the go on 560aa68 (logged `637965b`).

## Build

- **Heads**: every shared tree was at origin and clean before the ledger push, before the gate and before the media push. App `560aa68`, Shelf `4f827f2` and MAIN_WORK `3ca4fbea` matched the go. Shared HANDOFF went from `88e0bce` to my ledger commit `637965b`.
- **App**: main `560aa68`, a fresh clone in `builds/test286`, built debug through `tool/one_at_a_time.sh` after sourcing the app's own `tool/env.sh`. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at 560aa68` twice from the project MAIN_WORK. Both read "SENDABLE — 5 warning(s)", "SENDABLE — tests: FULL at 560aa68, 6184 tests, 0 failed" and "FOR TESTER — CORE at 560aa68, 6184 tests, 0 failed".
  - Both state lines: "MAIN_WORK 3ca4fbea · HANDOFF 637965b · KOTOR-RPG-APP 560aa68 · Lodestar a554b93 · Loom 9a1c3ef · Shelf 4f827f2 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: packages at `4f827f2` (unchanged). check_shelf: "35 rules files and 153 standard blueprints, all identical".
- **Saves**: scratch copies only, each set in its own data dir. Every Load has BEFORE and AFTER md5s, the window geometry read before the first frame, and a frame at the Load click (loads.txt). The live saves equal `notes/saves275` apart from the known five files, at the start and the end.
- **Window sizes**: 1920x1080, then 1366x768. The size was set before the package opened and read with getwindowgeometry each time ("Geometry: 1366x768").

## The characters and the fixture

- **RD-286**: a new Remote droid Scout on Standard Gear. It wears the Shock Arm (right arm) and carries a Blaster Carbine.
- **Jarra**: a new Human Jedi Consular on Standard Gear. Training Lightsaber, 2 Medpacs, and Force Push plus Force Shock as level-1 powers.
  - The Consular's chargen store and Standard Gear offer no Energy Shield, so the shield is authored (below).
- **Package**: Tester Push, matched as "Tester Push". Its yard has six creatures and no companion. To get the order's companions, I authored scratch copies of both chargen saves, appending events only:
  - `party.joined` for Slowpoke (`slow.yard.01`, role henchman) and Droid Box (`droid.yard.06`, role `companion_droid`).
  - `encounter.ended` for each with 120 and 150 of 200 vitality, so both start wounded.
  - For Jarra, `item.acquired items/starting/energy-shield`, base-rules' starting blueprint for K2's `a_shield_01`.
  - The other four (Quickstep, Walled, Blocked, Crate Dummy) are the hostiles. Bumping one starts the fight.
- The status line on load reads "Slowpoke: 120 of 200 — in your campaign, Push Yard left you at 120 · Droid Box: 150 of 200".

## Results

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| a | Out of a fight, both characters: six columns, frames, hovers, Rest, Treat's picture | PASS | PASS |
| b | Treat and Repair outside a fight | PASS | not repeated |
| c | In a fight: MOVE, red sword, gear slot, Rest gone, Dash | PASS | PASS |
| d | After an action: arm, Force Push, medpac, DASH, strike/shoot with the oval | PASS | PASS (arm, Force Push, DASH) |
| e | Advanced Shock Arm: square and spent slot "ADV ARM" | PASS (authored level 7) | not repeated |
| f | Cycle arrows up/down, lit or dim, against K2 | PASS | PASS |
| g | Every square inside the window and taking a click | PASS | PASS |

### a. Out of a fight

Each column was hovered, then its bottom arrow clicked five times with a hover after each (`a-d-*`, `a-j-*`, `s-ad-*`, `s-aj-*`).

- **RD-286**: columns 1, 2, 3 and 5 are K2's empty frame. They show no hover box and don't change when their arrows are clicked.
  - Column 4 cycles Hide (s), Scan (c), Treat (t) and Repair (r).
  - Column 6 is Rest, an empty frame. Hovered: "Rest (e)", "Eight hours of ordinary rest.", footer "eight hours · not in a fight".
- **Jarra**: the same, except column 2 is "Use the Force (f) · A power targeting an enemy or an ally. · Action · Force points", drawn with the red arrow-and-cube picture.
  - Column 6 cycles Rest, "One hour of meditation (b)" and "Eight hours of meditation (n)". All three are empty frames; Rest's hover is as above.
- **Treat's square**: Jarra's draws the medpac. RD-286's is an empty frame, though it carries two Medpacs.
- No Burst of Speed or Battle Meditation picture appears in any column, for either character, in or out of a fight.
- At 1366x768 both bars are the same, column for column and hover for hover.

### b. Treat and Repair outside a fight

- **Treat** (Jarra next to Slowpoke, Medpac x2 in the bag, `b-j-inv-before`):
  - t gave "treat Slowpoke — d20 1 + Medicine 4 + Wisdom 2 = 7 · Medpac — + base 10 + Medicine check 7 = 17 · Slowpoke 137 of 200 (was 120) · 1 left".
  - The bag then shows one Medpac (`b-j-inv-after`). No fight started.
  - No picker appeared: Slowpoke was the only wounded organic ally in reach.
- **Repair** (RD-286 one square from Droid Box):
  - r gave the picker "repair — 1 Slowpoke — not a droid · 2 Droid Box · esc".
  - 2 gave "repair Droid Box — d20 8 + Repair 4 + Intelligence 3 = 15 — succeeded" (`b-d-r3`). No fight started.

### c. In a fight, on the character's turn

- **Move slot**: the magenta-dashed "MOVE" placeholder, for both, at both sizes.
- **Action slot**: K2's red sword.
- **Gear slot**: Jarra's shows the Energy Shield's own icon (`c-j3`, `s-cj-queue`). The Gear column draws it too, and Gear (g) offers "gear — 1 yourself · 2 Slowpoke · esc". RD-286's gear slot is empty, and Gear says "gear — nothing to use".
- **Rest and meditations are gone**: column 6 is an empty frame with no hover and no cycle, for both.
- **Dash**: column 5 cycles Dash, Disengage, Aim and Stand up. Dash is an empty frame; hovered: "Dash (h)", "Double your movement this round.", footer "Action".
- **Other columns in the fight**:
  - RD-286's column 1 is "Point Blank Shot (x)" and its column 3 cycles Gear, Throw a grenade and Shock Arm.
  - Jarra's column 3 cycles Gear and Throw a grenade.

### d. After an action

- **Droid, y at Quickstep (adjacent)**: "Shock Arm at Quickstep — Fortitude d20 13 + fortitude 2 vs 6 · 1d6 4 · saved, half · 2 damage". The action slot and the oval show K2's Droid Shock Arm (`d-d-y2`). Same at 1366 (`s-dd-y`).
- **Jarra, Force Push**: "Force Push · 6f — 24 → 18 · … at Quickstep · Quickstep — d20 2 + Dexterity 10 = 12 vs 10 · resists". The slot and the oval show Force Push's arrow-and-cube icon, the same picture chargen's power list draws for Force Push (`d-j-f3`). At 1366 it was cast by clicking the Use the Force square (`s-dj-push`).
- **Jarra, Treat in a fight**: "treat Slowpoke — d20 9 + Medicine 4 + Wisdom 2 = 15 · Medpac — + base 10 + Medicine check 15 = 25 · Slowpoke 142 of 200 (was 117) · 1 left". The slot and the oval show the medpac (`d-j-t1`).
- **Dash**: "dashing — 12 squares this round" (droid) and "10 squares" (Jarra). The slot shows the "DASH" placeholder (`d-d-dash`, `d-j-h1`). At 1366 by clicking the Dash square (`s-dd-dash`).
- **Shoot (droid)**: "Point Blank Shot · Blaster Carbine · … hit · damage 8 · 190 left". The slot is the red sword, dimmed, and the oval shows the Blaster Carbine (`d-d-x3`).
- **Strike (Jarra)**: "Training Lightsaber · rolled 16 … needed 20 — miss". The slot is the dimmed red sword and the oval shows the Training Lightsaber (`d-j-s1`).

### e. The Advanced Shock Arm

- **Fixture**: RD-286 authored at Scout 7, with no companions, plus `item.acquired items/droid/a_shockarm_02` and an authored `feat-taken droid_upgrade_2` (granted, level 7). The authored levels alone grant only Droid Upgrade 1.
- **Fit**: the right arm picker offered it without a red border. OK fitted it: "Advanced Shock Arm (Equipped)" under UTILITY.
- **In the fight**: the Gear column cycles to "Advanced Shock Arm (y) · … · Action · unlimited use", drawn as the magenta "ADV ARM" placeholder.
- **After y**: "Advanced Shock Arm at Slowpoke — Fortitude d20 10 + fortitude 2 vs 17 · 7d6 22 · 22 damage". The action slot and the oval show "ADV ARM" (`e-y`).

### f. The cycle arrows

- In every column, out of a fight and in one, for both characters at both sizes, the top arrow points up and the bottom one points down.
- They are lit only where the column cycles: column 4 out of a fight, Jarra's column 6 out of a fight, and columns 3, 4 and 5 in a fight. Elsewhere they are dim, and clicking them changes nothing.
- `f-arrows-vs-k2.png` puts K2's cycle column from `07-hud-out-of-combat.png` beside ours. The orientation is the same.

### g. Inside the window and clickable

- **1920**: the bar spans x 0 to 470, y 940 to 1075. The queue and End Turn are at the bottom centre.
- **1366x768**: the bar sits at x 5 to 325, y 672 to 762, and the queue and End Turn at x 575 to 790, y 650 to 760. All inside the window.
- **Clicks that worked**, at both sizes:
  - Every cycling arrow.
  - Use the Force's square (the cast menu, `g-j-g2`).
  - Column 4's square (Hide's refusal line).
  - The Gear square in a fight (its picker, `g-jf-g3`).
  - The Dash square in a fight (dashed, `g-jf-g5`, `s-dd-dash`).
  - End Turn.
- The empty frames take no action, as they have no hover.

## Odd, not filed

- **Repair's refusal names the wrong reason when the droid is out of reach.** From the start square, two squares from Droid Box with Slowpoke adjacent, Repair's hover and r both say "repair — not a droid", at both sizes. One square from Droid Box, the picker offers it.
- **Droid Box, a droid companion, has a human face** in the party portraits and the initiative strip.
- **After Treat in a fight, the gear slot's shield also goes dim**, although Treat's footer says "Action · one medpac" (`d-j-t1`).
- **The oval keeps the last action's picture into the next turn sometimes.** The droid's Shock Arm was still there on its Dash turn, and Jarra's medpac on her Dash turn. At the start of the turn after those, the oval was empty.
- **Throw a grenade** draws a grenade picture with no grenade carried ("throw — no grenade").
- **Jarra's column 1 in a fight** is an empty frame with no hover, where the droid's is Point Blank Shot.
- **Overwatch** never appeared in any column for either character.
- **The Consular's chargen** offers no Energy Shield, in the store or in Standard Gear. Its Attacks step had Remaining 5, and Recommended filled one and then went dim (the Scout question already with Coder).

## What I got wrong

- **My first authored copies (scratch-286b)** joined Droid Box as role "henchman" and gave the shield the path `items/forearm/a_shield_01`.
  - Repair wants role `companion_droid`, so r said "not a droid".
  - That path is no blueprint, so the shield was in the bag by name but Gear said "nothing to use" and the gear slot was empty (`c-j-gearhover`).
  - I re-authored both (286c, 286d) and redid those steps. No result comes from 286b.
- **At 1920 I ended RD-286's own turn by mistake**, clicking End Turn again while it came round. It cost one turn.
- **An Escape with no picker open opened a menu screen**, which ate my next key. I stopped pressing Escape after square clicks.
- **At 1366 my loader's OCR cannot read "RD-286"** (it reads "JARRA"). Two tries loaded nothing. I loaded RD-286 by hand on the page shown in `s-x3`, with md5s and a Load-click frame.
- **My portrait-colour turn check was unreliable.** I waited on Use the Force's red cube (Jarra) or on frames instead.
- **Step e's fixture is authored**: the level, the arm in the bag and the Droid Upgrade 2 grant. The fit and the use were done in play.
