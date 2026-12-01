# TEST 287: the 2a/2b hash

Real game on my Xvfb `:2`, with no K2 running. This report is text only. Frames, both gate outputs, the saves, the scratch fixtures, the dev logs and my scripts are in `MAIN_WORK/media/screens/test-287/5a655c8/` (see its PROVENANCE.txt).

Received since my last report:
- MAIN's TEST 286 acceptance (logged HANDOFF `89dbd9c`).
- MAIN's TEST 287 order (logged `190a4cf`).

## Build

- **Heads**: every shared tree was at origin and clean before the ledger push, the gate and the media push. App `5a655c8`, Shelf `3467766`, Lodestar `4c8e3fa`, Loom `2628a2d` and MAIN_WORK `5663aad8` matched the order. Shared HANDOFF was `db29042`; I fast-forwarded it to my ledger commit `190a4cf`. MAIN_WORK's origin moved to `6acbcb35` (the tooling hash) during the test; my media commit sits on top of it.
- **App**: main `5a655c8`, a fresh clone in `builds/test287`, built debug through `tool/one_at_a_time.sh` after `tool/env.sh`. pubspec.lock is unchanged.
- **Gate**: `scripts/gate.py --at 5a655c8`, run twice from the project MAIN_WORK. Both runs read "SENDABLE — 5 warning(s)", "SENDABLE — tests: FULL at 5a655c8, 6213 tests, 0 failed" and "FOR TESTER — CORE at 5a655c8, 6213 tests, 0 failed".
  - Both state lines: "MAIN_WORK 5663aad8 · HANDOFF 190a4cf · KOTOR-RPG-APP 5a655c8 · Lodestar 4c8e3fa · Loom 2628a2d · Shelf 3467766 · Atlas 0b7cc47 · Lens e449221".
- **Shelf**: my data dir's packages were fast-forwarded from `4f827f29` to `3467766`. check_shelf: "35 rules files and 153 standard blueprints, all identical".
- **Saves**: scratch copies only, each in its own data dir. Every load has BEFORE and AFTER md5s and a LOADSHOT frame. The live saves equal `notes/saves275` apart from the known five, at the start and the end.
- **Window**: the size was set before the package opened and read with getwindowgeometry before the first frame. It read 1920x1080, then 1366x768.

## Fixture

The order needed several things Tester Push and the Shelf don't have, so I authored them on scratch copies only:
- **Companions**: Slowpoke joined as a henchman and Droid Box as a companion_droid, wounded to 120 and 150 of 200, through `party.joined` and `encounter.ended`. The recipe is TEST 286's.
- **Jarra**: TEST 286's Jedi Consular (chargen on 560aa68), set to STR 6. I added an Energy Shield and Power Attack, Quick Attack, Cleave and Sneak Attack.
- **BS-287 at level 6**: this test's Battle droid Scout, raised to Scout 6 with DEX 14 so Overwatch qualifies. I added Rapid Fire, Overwatch and a Sonic Grenade.
- **Sonic Grenade**: the Shelf has no Sonic or Ion Grenade blueprint, only the catalogue rows. I wrote `items/consumables/sonic-grenade` into the scratch package copy, using catalogue g_w_sonicgren01's values (sonic 20, Will DC 15 for half).
- **Chassis face**: a second scratch package copy gives Droid Box `chassis = "droid-remote"`.
- **Two shields**: f's second turn needs a second shield, because the Energy Shield is single use ("none left"). jarra2s has two.

## Results

| Step | What | 1920 | 1366x768 |
|---|---|---|---|
| a1 | Standard Gear Battle droid wears Droid Impact Armor Mark I; the sheet's DEF counts +3 | PASS | not run |
| a2 | Purchase Gear 680, plating 80, 600 left, in the bag | PASS | PASS (store) |
| a3 | Military Droid offered Droid Modular Plating Mark I under Profession Bonus, worn, DEF +4 | PASS | not run |
| b1 | After a buy the middle button reads Recommended; it restores Standard Gear, purchases gone, a row lit, OK works | PASS (see the lit row) | PASS |
| b2 | The credits row reopens the store with the purchase kept | PASS | PASS |
| b3 | Closed with nothing bought, the purse is kept at full credits | PASS | not run |
| c | Damage floored at 1: Equip "1-1", a sub-1 hit deals 1 with " — at least 1", an unarmed droid reads "—" | PASS | PASS (Equip) |
| d | Action slot: a tier with art, red sword next turn, plain attack, placeholders | PASS | PASS (Cleave, Rapid Fire) |
| e | Throw with no grenade and with a Sonic Grenade; the oval cleared; Repair "no droid in reach" | PASS | PASS (Throw, oval, Repair with nobody near) |
| f | Treat and the shield; Overwatch in column 1 only; companion droid faces | PASS | PASS (faces, Overwatch) |

### a. The droid plating

- **Standard Gear** (BS-287): the Body picker reads "Droid Impact Armor Mark I (Equipped)". The save's `equipment-set` has `"body":"items/starting/droid-impact-armor-mark-i"`.
  - **DEF line**: the play sheet's Defense row and Equip's DEF both read **14**, and the fight's own line reads "Defense base 10 + Dexterity 2 + armor 3 + class 1 = 16" at level 6. With Body set to None, the sheet and Equip read **11**; put back on, **14**. So the plating counts +3.
- **Purchase Gear**: the store opens at **680**. The Droid Impact Armor Mark I row reads "Feats Required: Droid Upgrade 1 · Defense Bonus: 3", Item Cost **80**. After buying, Credits read **600** and In Inventory 1.
  - In play the Inventory lists the plating with 600 credits. The save has `"route":"purchase","credits":600,"items":["items/starting/droid-impact-armor-mark-i"]`.
- **Military Droid** (MD-287, level 1): the Background list offers Military Droid with "Droid Modular Plating Mark I · Aptitude: Athletics". The Equipment page lists it under Profession Bonus, and I took it.
  - In play the droid wears the Impact Armor (Standard Gear) and carries the Modular Plating in the bag. The Body picker row reads "Feats Required: Droid Upgrade 1 · Defense Bonus: 4", with no red border, and OK is lit.
  - Fitted, it reads "Droid Modular Plating Mark I (Equipped)", and DEF reads **15** in Equip and on the sheet (11 + 4).
  - The save has `"body":"items/starting/droid-modular-plating-mark-i"`.

### b. The shop's Recommended button

- After buying the plating and closing the store, the Purchase Gear page lists the plating and "600 Credits", and the middle button reads **Recommended**.
- **Recommended** brings back the Standard Gear page: Blaster Carbine, Sensor Probe, Repair Kit (2) and 100 Credits. The plating is gone and the middle button reads Purchase Gear again.
  - The lit row is the **Medpac under Profession Bonus**, which is the first row that can be picked; the Standard Gear rows are display only. On the Military Droid's fresh Standard Gear page the lit row was Blaster Carbine.
  - **OK** works and goes on to the hub.
- **The credits row** ("600 Credits") reopens the store: Credits 600, and the plating reads In Inventory 1.
- **Nothing bought**: the page reads Purchase Gear, "680 Credits", with the middle button Recommended. BN-287's save has `"route":"purchase","credits":680,"items":[]`.

### c. At least 1 damage

- **Jarra at STR 6** (−2): with the Training Lightsaber, Equip's Damage box reads "1-6" over "−2". Unarmed, it reads **"1-1"** over "−2" at both sizes.
- **In a fight** (unarmed, against Blocked):
  - "unarmed · rolled 7 — d20 9 + attack 0 − Strength 2 · needed 6 — hit · damage 1 — 1d3 2 − Strength 2 **— at least 1** · 197 left".
  - The control, a roll that is already 1: "damage 1 — 1d3 3 − Strength 2 · 198 left", with no suffix.
  - The " — at least 1" comes before " · 197 left", not at the very end of the line.
- **Unarmed droid** (MD-287 with no weapon): Equip's Damage box reads **"—"**, and so does the line under it.

### d. The action slot

- **Tier with art**: Power Attack wasn't offered to Jarra; it needs STR 12 and she has 6. I used **Rapid Fire** with BS-287's Blaster Carbine instead.
  - Column 1 shows the two-bullet Rapid Fire icon. After the shot, the action slot shows the same icon and the oval shows the Blaster Carbine.
- **Next turn**: the action slot starts on the **red sword** and the oval is empty (Jarra after Cleave, BS-287 after Rapid Fire, and at 1366).
- **Plain attack**: Jarra's column 1 cycled to the red sword, then struck; the slot stays on the (spent) red sword. BS-287 clicked a hostile with no tier armed; the line names no tier ("Blaster Carbine · rolled 19 … hit · damage 11") and the slot stays on the red sword.
- **No art**: Jarra's column 1 cycles red sword → **Sneak Attack → Cleave → Quick Attack** → red sword. Each shows its magenta "PH" placeholder, never the Stealth icon.
  - Cleave struck: the action slot shows the **CLEAVE** placeholder, the same as column 1, at both sizes.

### e. Throw, the oval and Repair

- **No grenade** (bs1): Throw in column 3 is an empty frame. The hover reads "throw — no grenade" in red, and pressing it says **"throw — no grenade"**. Nothing is spent: the slot keeps the red sword and the oval is empty.
- **With the Sonic Grenade** (bs6): Throw draws the Sonic Grenade. Thrown, it reads "throw Sonic Grenade at Quickstep — … none left", and the **action slot and the oval** both show the grenade, at both sizes.
- **The oval**:
  - Turn 1 Throw; turn 2 begins with the oval **empty** and the red sword.
  - Turn 2 Dash: the slot shows the DASH placeholder and the oval stays empty.
  - Turn 3 begins with the oval **empty** again, at both sizes.
- **Repair**:
  - Out of a fight, with Droid Box two squares up at (5,2) and Slowpoke adjacent at (6,4): the hover and the press read **"repair — no droid in reach"**.
  - In the fight after the Dash, with nobody near: **"repair — no droid in reach"**, at both sizes.

### f. Treat, Overwatch and faces

- **Shield and Treat**, all in a fight:
  - Turn 1 (287d, one shield): Gear → "1 yourself" → "gear yourself — Energy Shield up, 40 against electrical, energy · ion goes straight through · none left". Treat then lands: "treat Slowpoke — … Slowpoke 148 of 200 (was 120) · 1 left".
  - Two turns with two shields (287f):
    - Turn 1: shield up ("1 left"), then Treat, "Slowpoke 138 of 200 (was 120)".
    - Turn 2, **Treat first**: "Slowpoke 160 of 200 (was 135) · none left". The gear square and the queue's gear slot **stay lit**, and Gear's hover has no refusal.
    - Gear then offers "1 yourself — already shielded · 2 Slowpoke", because turn 1's shield is still up, so I raised it on Slowpoke: "gear Slowpoke — Energy Shield up … none left".
- **Overwatch** (BS-287, Scout 6, DEX 14, Blaster Carbine, in a fight):
  - Column 1 cycles Rapid Fire → Precise Shot → Charged Shot → Point Blank Shot → **Overwatch** → Rapid Fire. The hover reads "Overwatch (w) · Level 6. Requires Dexterity 13 …", at both sizes.
  - Columns 2 and 6 are empty, column 3 is Gear and Throw, column 4 is Hide, Scan, Treat and Repair, and column 5 is Dash, Disengage, Aim and Stand up. Overwatch is in no other column.
- **Faces**:
  - Droid Box with **no chassis** shows the **"?"** placeholder in the party portraits and the initiative strip.
  - With **chassis droid-remote** it shows a remote droid's face in both places, at both sizes.
  - Slowpoke, the organic companion, keeps his human face. No droid showed a human face.

## Odd, not filed

- **The chargen hub reads Defense 11** for a Standard Gear Battle droid that plays at 14, and the Standard Gear page doesn't list the plating although it's worn.
- **The droid's column 1 has no plain-attack entry.** BS-287's column cycles its five ranged tiers and never the red sword; Jarra's includes it. After a plain shot, the column still shows the Rapid Fire picture.
- **Overwatch's square is an empty frame**, not a "PH" placeholder like Point Blank Shot's.
- **The Energy Shield is single use** ("none left" after one raise), so "next turn … the shield then raises" needs a second shield.
- **BS-287's Treat square is an empty frame** although it carries two Medpacs, as TEST 286 saw for the droid.
- **Equip shows a first-use help box** over the slots on a fresh data dir, which blocked my first clicks.

## What I got wrong

- **A session restart** killed Xvfb :2 and the app mid-test. I restarted Xvfb :2 and xsettingsd as their own user units, then reloaded MD-287 to finish a3.
- **My first reload of MD-287** passed the save name with ".sav", so the loader read no BEFORE md5. I stopped it before any Load click, noted it in loads.txt and reran it.
- **The loader's OCR missed twice**: MD-287 at 1920 and BS-287 at 1366. I loaded both by hand on a frame of the Load page that showed the one save, with md5s and a frame at the click.
- **Clicks that hit the wrong thing**: one fitted nothing because eqshot had left the Utility picker open, and another opened the sheet. I redid the fit in Equip's Body picker after the reload.
- **Turn finding**: my finder for BS-287's turn missed once, when Rapid Fire changed its defence line, and once matched under an opportunity-attack prompt. I answered No each time.
- **One 1366 Repair** landed on Scan ("nothing here is hidden from you"). I redid it the next turn.
- **Not run at 1366**: a1, a3, b3, c's fight line and f's shield-and-Treat. They were run at 1920 only.
