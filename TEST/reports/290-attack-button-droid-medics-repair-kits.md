# TEST 290: the Attack button, droid medics and repair kits

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, the saves, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-290/902f440/` (commit `24b70ac5`; see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 289 acceptance, the addendum acceptance and the TEST 290 order (logged HANDOFF `d54b481`).

## Build

- **Heads**: every shared tree was at origin and clean before the gate: app `902f440`, Shelf `0f2d620`, Loom `f72048e`, MAIN_WORK `d0608dd6`, Lodestar `4c8e3fa`, Lens `e449221`, Atlas `0b7cc47`, HANDOFF `d54b481`. These match the order.
  - The one exception is `KOTOR-RPG-APP-owner`, at `fcf7d0cd` while its upstream is `902f4407`. It is not my tree and I did not touch it.
- **App**: main `902f440`, a fresh clone in `builds/test290`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`. pubspec.lock is unchanged (md5 `bd46cf17`).
- **Gate**: `scripts/gate.py --at 902f440`, run twice from the project MAIN_WORK. Both runs read "SENDABLE — 6 warning(s)", "SENDABLE — tests: FULL at 902f440, 6249 tests, 0 failed" and "FOR TESTER — CORE at 902f440, 6249 tests, 0 failed".
  - Both state lines: "MAIN_WORK d0608dd6 · HANDOFF d54b481 · KOTOR-RPG-APP 902f440 · Lodestar 4c8e3fa · Loom f72048e · Shelf 0f2d620 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: check_shelf: "35 rules files and 166 standard blueprints, all identical".
- **Saves**: new chargen throughout, each character in its own fresh scratch dir, and every fixture a copy in its own dir. The live saves equal `notes/saves275` apart from the known five, at the start and the end.
- **Window**: the size was set before the package opened and read with getwindowgeometry before the first frame: 1920x1080, then 1366x768.
- **Help boxes**: closed by `okhelp290.sh` (one-end rule, raw frame before any click).

## Fixtures

All fixtures are listed in `fixtures.txt`, each with its source md5 before and after (always unchanged), and every load in `loads.txt` with BEFORE/AFTER md5. The fixtures use:
- the two Push Yard companions through `party.joined`: Slowpoke (henchman) and Droid Box (companion_droid);
- wounds through `encounter.ended`: Slowpoke 120, Droid Box 150, the player 3;
- the Self-Diagnostic feats through `character.feat-taken`;
- Power Attack and Overwatch through `character.attack-taken`;
- for the Advanced-only fixtures, `mkdrop290.py`, which drops the basic Repair Kits' `item.acquired` lines.

The game autosaves into the loaded scratch save, so a fixture that has been played is never reused. A fresh copy is made instead.

At 1366 the loader's OCR missed most save names. Each such load went through `ldh290.sh`: it frames the Load page, clicks the dir's only row, frames that, presses Load, and logs a HAND LOAD with its own md5s.

## Results

Every step was run at both sizes.

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| 1 | Attack button: col 0 "Attack", Power Attack then Attack gives Strike/Shoot with no tier, col 0 Attack again | PASS | PASS |
| 2 | Treat by each chassis heals a hurt organic, medpacs drop by one | PASS (4 chassis) | PASS (4 chassis) |
| 3 | Treat on self or another droid refused, no count change; organic treater on a droid the same | PASS | PASS |
| 4 | A hurt droid's medpac from Inventory refused, nothing spent | PASS | PASS |
| 5 | Battle and Assassin Skills list Treat Injury as a class skill | PASS | PASS |
| 6 | Non-Battle droid Scouts carry 2 Repair Kits, no price | PASS | PASS |
| 7 | Battle droid: 2 Advanced kits, base 25, SD d4, Improved d8 | PASS on the Advanced-only fixtures; see Finding 1 | PASS on the same fixtures |
| 8 | Kit at full health: "unhurt", no kit spent | PASS | PASS |
| 9 | Organic with a kit repairs a droid companion; kit refused on an organic | PASS with the Machinist; see Finding 2 | PASS with the Machinist |
| 10 | Kit from Use Item as an organic: refused | PASS | PASS |
| 11 | No kit: "repair — no repair kit"; Treat never spends a kit | PASS | PASS |
| 12 | Parts terminal: Parts spent, kit kept | PASS | PASS |
| 13 | No 80cr on Medpacs, no 230cr on the Initiate item, no "kit" line on a picked saber row | PASS | PASS |
| 14 | "OVERWATCH" whole | PASS (tight; Odd one 4) | PASS (tight; Odd one 4) |
| 15 | Shock Arm pane text on the Remote and Astromech | PASS | PASS |
| 16 | Guardian Recommended spends every point | PASS (cross-class leftover recorded) | PASS (the same) |

### Step 1: the Attack button

- **Guardian** (guapa fixtures, Power Attack taken):
  - In a fight, col 0's first slot is a red sword. Its hover reads "Attack (x) / Strike / Action".
  - Cycling to Power Attack and clicking it gives the line "Power Attack".
  - Cycling back to Attack and clicking it gives the line "Strike".
- **The swing, with no Power Attack term**:
  - 1920: "Training Lightsaber · rolled 12 — d20 9 + attack 1 + Strength 2 · needed 6 — hit · damage 4 — 1d8 1 + Strength 3 · 196 left".
  - 1366: "Training Lightsaber · rolled 16 — d20 13 + attack 1 + Strength 2 · needed 6 — hit · damage 5 — 1d8 2 + Strength 3 · 195 left".
- **After the swing**: col 0 hovers "Attack (x) / Strike / you have already acted". On the next turn, clicking col 0 gives "Strike" again.
- **Battle droid Scout 6** (bs6 fixtures):
  - Col 0 cycles Attack (x) "Shoot", Rapid Fire, Precise Shot, Charged Shot, Point Blank Shot (placeholder) and Overwatch (placeholder).
  - Attack gives "Shoot".
  - 1366 shot: "Blaster Carbine · rolled 7 — d20 5 + attack 4 + Dexterity 2 − point blank 4 · needed 6 · 1 square, increment 12 — hit · damage 8 — 1d12 6 + Dexterity 2 · 192 left · a shot uses Dexterity, not Strength". There is no tier term.
  - In both Battle droid fights the hostile shown on the right is named Slowpoke, who was not in the party in those fixtures.

### Steps 2 to 4: droid medics

- **Step 2**: one medpac on Slowpoke (120 of 200) from each chassis. Medpacs went 2 → 1 every time, and kits stayed at 2.

  | Chassis | 1920 | 1366 |
  |---|---|---|
  | Battle | 141 | 142 |
  | Assassin | 144 | 143 |
  | Remote | 156 | 138 |
  | Astromech | 141 | 148 |

- **Step 3, self**: "yourself — droids are mended by Repair".
- **Step 3, droid on droid**: the Battle droid next to Droid Box gets the picker "1 yourself — droids are mended by Repair · 2 Slowpoke · 3 Droid Box — droids are mended by Repair". Picking 3 gives "Droid Box — droids are mended by Repair". Medpacs and kits are unchanged.
- **Step 3, organic Machinist next to Droid Box**: "treat — 1 Slowpoke · 2 Droid Box — droids are mended by Repair · esc". Picking 2 gives the same refusal, and medpacs are unchanged.
- **Step 4**: the hurt Assassin's Use Item on Medpac gives "Medpac — droids are mended by Repair", and both medpacs are kept.

### Steps 5 and 6

- **Step 5**: the Battle and Assassin Skills pages show Medicine ("Treating injury") as "Class Skill", cost 1.
- **Step 6**: the Assassin, Remote and Astromech each carry 2 Repair Kits. Their rows show no price.

### Step 7: Battle droid kits

All repairs are on the droid itself, at 3 of 10.

| Fixture | 1920 | 1366 |
|---|---|---|
| Mixed bag (Repair Droid: 2 Advanced + 2 basic) | "Repair Kit — + base 15 + Repair check 19 = 34", basic 2 → 1, Advanced 2 kept | "Repair Kit — + base 15 + Repair check 23 = 38", the same counts |
| Advanced only | "Advanced Repair Kit — + base 25 + Repair check 19 = 44 · yourself 10 of 10 (was 3) · 1 left", Advanced 2 → 1 | "+ base 25 + Repair check 23 = 48", Advanced 2 → 1 |
| Advanced + Self-Diagnostic | "+ Self-Diagnostic d4 4 = 48" | "+ Self-Diagnostic d4 2 = 50" |
| Advanced + Improved Self-Diagnostic | "+ Self-Diagnostic d8 4 = 48" | "+ Self-Diagnostic d8 2 = 50" |

- The mixed-bag SD and ISD runs at 1920 gave "+ Self-Diagnostic d4 4 = 38" and "d8 4 = 38". I did not repeat those two at 1366, because the Advanced-only runs above cover the terms.
- The d20 is the same within each size (15 at 1920, 19 at 1366), so the totals differ only by the term under test.
- With the Improved feat, the term is labelled "Self-Diagnostic d8", not "Improved Self-Diagnostic". I am noting this, not filing it as a defect.

### Step 8

A Battle droid at full health uses Use Item on Repair Kit: "Repair Kit — unhurt". The kit is kept.

### Step 9: an organic with a kit

- **Picker**: Machinist next to Droid Box, bar Repair (the wrench): "repair — 1 Slowpoke — This kit can't be used on living beings. · 2 Droid Box · esc".
- **Repair**: picking 2 gives the following, and the kit leaves the bag:
  - 1920: "repair Droid Box — d20 5 + Repair 4 + Intelligence 2 = 11 · Repair Kit — + base 15 + Repair check 11 = 26 · Droid Box 176 of 200 (was 150) · none left".
  - 1366: "… d20 12 … = 18 · … = 33 · Droid Box 183 of 200 (was 150) · none left".
- **Right-click menu**: on an adjacent organic hostile in the Push Yard, with fresh plain copies of the Machinist chargen saves (mac3-290, mac3-s290), the menu reads "Examine (Xenology)" and a greyed "Repair — This kit can't be used on living beings." at both sizes.
  - Clicking the greyed row puts that same line on the status line. No fight starts, and the kit stays.

### Steps 10 to 12

- **Step 10**: the Machinist's Use Item on Repair Kit gives "Repair Kit — This kit can't be used on living beings.", and the kit is kept.
- **Step 11**:
  - With no kit (the Engineer at 1920, and the Machinist after spending its only kit at both sizes), r and the bar both give "repair — no repair kit".
  - With no medpac left, Treat gives "treat — no medpac", and the kit count is unchanged.
  - No Treat in the whole test spent a kit.
- **Step 12** (Locked and Trapped, maclt fixtures): the panel's menu is active from the next square.
  - The terminal offers "1 [Repair] Reroute the power coupling. (1 part)" with Repair 6 and Parts 1.
  - Reply 1 gives "Reroute the power coupling. — 1 part spent". Parts leave the bag and the Repair Kit stays.
  - A "Journal Entry Added" box appears (Odd one 3).

### Steps 13 to 16

- **Step 13**:
  - The Medical Droid's "2 Medpacs" pane has no 80cr.
  - The Initiate's item row has no 230cr.
  - The picked Discharge Energy Cell row's pane reads "Special: Upgrade Item, Lightsaber / Massive Criticals: 1-3", with no "kit" line.
- **Step 14**: the Overwatch placeholder reads "OVERWATCH" in full at both sizes (Odd one 4).
- **Step 15**: on the Remote and the Astromech, the pane reads "Astromechs and remotes come with one; most never use it for anything but spot-welding."
- **Step 16**: Human Jedi Guardian, Recommended on Skills.
  - Remaining 0 at both sizes.
  - Class skills: Athletics 2, Awareness 2, Medicine 4, Mysticism 4, Persuade 2.
  - Cross-class: Demolitions 2 and Stealth 1. The last points go to Stealth.
  - Class skills were not at their maximum when Recommended chose cross-class ones (Finding 3).

## Findings

1. **Step 7 premise.** The Battle droid Scout from the Medical Droid programming carries 2 basic Repair Kits, not Advanced. Advanced kits come only with the Repair Droid programming, which carries both kinds. With both kinds in the bag, Repair spends the basic kit first (base 15). To show base 25, I authored Advanced-only fixtures by dropping the basic kits. MAIN to rule whether the order's "a Battle droid has 2 Advanced Repair Kits", and the basic-first choice, are intended.
2. **Step 9 premise.** The organic Engineer's kit has no repair kit: computer spike ×2, medpac ×2 and treads. The organic Machinist carries Parts and a Repair Kit, so I used it for steps 9, 10 and 12, and kept the Engineer as no-kit evidence for step 11.
   - The order's "the menu reads 'Repair — This kit can't…'" is the right-click menu, as the commit message says. It passes there, and the picker line passes too.
3. **Step 16.** Recommended spends every point, but it puts 3 points into cross-class skills (Demolitions 2, Stealth 1) while class skills still have room.

## Odd ones

1. **The picker stays armed after a refused pick.** The next t or r only closes it, invisibly. Afterwards, three presses of r did not open the Repair picker (1920 and 1366), while the bar's wrench did.
2. **Hover tooltips** sometimes stop appearing after key presses. Moving the pointer away and back usually brings them back.
3. **The "Journal Entry Added" box** after the panel repair has no body text at either size.
4. **OVERWATCH** is whole but touches the dashed frame. At 1366 both ends touch.
5. **Portraits**: Battle droid portraits show the "?" placeholder in the turn order and the party.
6. **Gate warnings**: the gate lists "hazard.disarm-failed is READ and NOTHING CONSTRUCTS IT" and "item.quest-done is READ and NOTHING CONSTRUCTS IT" among its six.
7. **Battle droid fights**: in the bs6 fights a hostile is named Slowpoke (see step 1).

## Misses

1. **A blind Escape.** At 1920 in the first mac2 run after the void one, t acted at once on the single target, and I sent Escape without framing first. It opened Options, and a second Escape closed it. The frames are u-t0esc and u-r0esc. This breaks the standing rule; I have not done it since.
2. **Two void 1920 runs.** The rem2 and the first mac2 run never clicked Load because the OCR misread the name. The keys fell on the Load page, and those frames are void and noted in loads.txt. Both were rerun on fresh fixtures, and the NOLOAD guard and the hand-load fallback were added.
3. **Fixtures with the wrong wound name.** Seven 1920 fixtures were first written with the player's wound under a lower-case name. All were rebuilt before any load.
4. **The fixtures log.** My fixtures logging line printed event text where the source should be. The lines were rewritten from the md5s.
5. **The right-click menu.** I first tested step 9 only through the picker. I added the right-click menu at both sizes after reading the build's commit message.
6. **Frame names.** The 1920 fixture dir s wrote five frames named s-* that look like 1366 names. PROVENANCE says which.
7. **myturn290.sh at 1366** timed out because it reads 1920 pixel spots. I confirmed the next turn from the frame instead.
8. **A wrong slot at 1366.** My first bar click there landed on the Treat slot and opened the treat picker. I closed it with Escape after a frame showed the picker open, then cycled to the wrench.
