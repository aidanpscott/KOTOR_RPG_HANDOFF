# TEST 346: the complete recommended lists, every class (app 84ebbdd)

Real game on my Xvfb `:2`, Shelf 23cbcf2. This report is text only. Frames, logs, saves and scripts are in MAIN_WORK `d91a466b`, `media/screens/test-346/84ebbdd/`. Frame names are in brackets. Tags ending in 1 are 1920, tags ending in 2 are 1366.

Received since my last report: 1. TEST 345 ACCEPTED (logged at `4bb8498`). 2. TEST 346 GO (`7116acf`).

**Result: all seven steps do what the order asks, at 1920 and 1366. No class stopped on Auto except the Astromech at 16, as expected. One limit: Auto cannot enter or continue a prestige class, so those levels were taken by hand with each page's own Recommended button.** Every pick was the same at both sizes. No defect that stops play. Four observations below.

## Steps

| Step | Result at both sizes | How |
|---|---|---|
| 1 Low-ability Guardian to 12 | PASS | Auto, 11 levels (G121, G122) |
| 2 Consular into Sage at 7 | PASS | Auto to 6, Sage by Recommended (SA, SB) |
| 3 Battle droid Scout to 6 | PASS | Auto (B61, B62) |
| 4 Soldier 7 takes Pirate | PASS | Auto to 7, Pirate by Recommended (S7, PI) |
| 5 Dark and light Inquisitor | PASS | Auto to 6 (ID, IL) |
| 6 Medic, Gunslinger, Sith Marauder | PASS | Medic by Auto to 20 (M20); the other two by Recommended, 7 to 9 (GS, MR) |
| 7 Astromech Engineer to 16 | stops at 16, as expected | Auto (E16, ES) |

The picks were read from each save's own log and compared with the class's list in `recommended.toml`. "Rank" is the place in that list.

**Step 1.** All 8s is refused at character creation: "You must spend all of your points..." (du-attr8-ok). So Gwen is Str 8, Dex 8, Con 18, Int 14, Wis 12, Cha 12. No stop to 12. The form at 6 is Resilience, and the form at 12 is Aggression. All 13 attacks are Melee or Lightsaber, none ranged. Strength goes 8 to 11.

**Step 2.** Gale's Sage level at 7 takes Conditioning (rank 1), Force Stun, Critical Strike and the form Force Potency (rank 1). At 8, WIS goes 15 to 16, whether the level is Sage by Recommended (SB) or Auto is pressed (SA). In SA, Auto's level 8 is a Consular level: see Observation 1.

**Step 3.** Feats: Two-Weapon Fighting, Advanced, Master (ranks 1 to 3 of the droid list). DEX goes 12 to 13. No Hustler and no Armour Proficiency.

**Step 4.** Sol's Auto levels as Soldier raise STR, 16 to 17, at 4. The Pirate level at 8 raises DEX, 14 to 15, and leaves STR at 17. The feat is Hustler (rank 1). The attack is Reflex Fire: three melee attacks rank higher, and Sol fights with a blaster.

**Step 5.**

| | Powers taken, in order |
|---|---|
| Dark (alignment about 20) | Force Strangle, Force Shock, Force Scream, Force Push, Throw Lightsaber |
| Light (about 80) | Force Push, Throw Lightsaber, Force Stun, Beast Control, Force Distraction |

The alignment was set by an authored event on scratch copies.

**Step 6.**

| Class | Levels | Picks |
|---|---|---|
| Medic | 1 to 20 | feats ranks 1 to 7 in order, WIS 16 to 21 |
| Sith Marauder | 7 to 9 | form Ferocity (1); feats Toughness (1), Improved Toughness (2); powers ranks 2, 3, 5; attacks Power Attack (1), Forceful Slash (2); STR 12 to 13 |
| Gunslinger | 7 to 9 | feats ranks 2, 3, 4 (rank 1, blaster proficiency, was not taken); attacks Reflex Fire (2), Rapid Fire (4; rank 3 needs level 12); DEX 17 to 18 |

I also took a Smuggler and a Sith Assassin to 6 by Auto, with no stop. They are the bases for these two prestige classes. The Smuggler's three two-weapon feats, which Gunslinger needs, are authored.

**Step 7.** T3-47 goes to 15 with no stop. At 16 Auto stops with "level 16 needs your choice — attacks". Three things to know:
- It stops on the level-up hub with Attacks lit and Accept greyed, not on the Attacks page itself (E161-a-end). One click opens the page.
- On the Attacks page, 1 attack remains, Recommended takes nothing, and OK leads back to the hub (ES1-attrec).
- Nothing is lost. Back leads to the class page with the same line, then to play, and T3-47 is still level 15 with the level waiting (ES1-hub4, ES1-z-s). DEX is 12 at the stop, and Disarming Shot needs 13, which agrees with the owner's fix.

## Observations

**1. Auto levels only the first class a character holds.** It never enters a prestige class, and it does not continue one. Gale took Sage at 7, and Auto at 8 gave Consular 7, not Sage 2 (SA1, SA2). The code reads the same: `_levelUpClass` is the first class on the record. A player who takes a prestige class must take each of its levels by hand. MAIN's call whether that is wanted.

**2. Some lists rank a later step above the step it needs.** The game skips the later step until the first is held, so nothing stops, but the top picks come late or never. The Guardian's rank 1 (Forceful Slash) and rank 2 (Crushing Blow) were not taken in 11 levels, because Power Attack is rank 9 and lightsaber attacks were taken before it.

| Class | Chain, with each step's rank in the list |
|---|---|
| Soldier | Flurry 42, Whirlwind 17, Barrage 16 |
| Smuggler | Power Attack 44, Forceful Slash 9, Crushing Blow 45 |
| Jedi Guardian | Power Attack 9, Forceful Slash 1, Crushing Blow 2; Flurry 65, Whirlwind 4, Barrage 6; Critical Strike 13, Wounding Strike 3, Deathstroke 5; Charged Shot 104, Power Shot 7, Blast 8 |
| Jedi Sentinel | Critical Strike 3, Wounding Strike 1, Deathstroke 2 |
| Jedi Consular | Power Attack 59, Forceful Slash 5, Crushing Blow 60; Critical Strike 6, Wounding Strike 4, Deathstroke 7 |
| Sith Assassin | Power Attack 66, Forceful Slash 3, Crushing Blow 6; Flurry 10, Whirlwind 1, Barrage 5; Critical Strike 11, Wounding Strike 2, Deathstroke 4 |

Feats have it too: Sith Assassin has Improved Toughness at 2 and Toughness at 5. The Smuggler has Weapon Focus: Blaster at 3 and its proficiency at 9.

**3. Sage's skill list is too short to spend every point.** Recommended on Skills left 2 of 8 points at Sage 1, and the game asked to save them (SA1-s7-h1-unspent). The list has 6 skills and all were at their maximum. Most prestige lists are also 6 skills long. In every Auto run that stayed in its first class, no skill points were left over.

**4. Recommended is greyed on a new character's Feats and Powers pages.** It works on Attributes, Skills, Forms and Attacks there, and on every page at level-up. So a level 1 character's feats and powers still have to be picked by hand.

## Not covered

- Classes not played at any level: the other prestige classes, and the base classes not named above. I read their lists, but did not play them.
- Whether raising DEX to 13 by hand at 16 frees the Astromech. Read from the rules, not tried.

## Checks

- Gate at 84ebbdd: SENDABLE twice, 7 warnings, FULL 6951 passed, 0 failed. check_shelf: 42 rules files and 456 blueprints identical.
- 18 real character creations, nine characters at each size. 59 launches, each with its log. 128 saves scanned, 0 hits.
- Experience, alignment and the Smuggler's three feats were authored on scratch copies. Everything else was played.
- Several runs were repeated because my own scripts did not answer a box or find a row. None was a game defect. Those frames are not in the media.
- After the run: nothing of mine left but the display. The Dart lock was held by a test in `kotor-coder/app-auto`, not mine. I left it alone.
