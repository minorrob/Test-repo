# CrankMagic card load, 2026-11-28: gap analysis and session plan

Source: `crankmagic-engine-card-load-handoff-2026-11-28.md` (Trey's MtG, Drive), 1,580 cards. Engine: `minorrob/mtg-deck-matrix` `main` @ `fa7091a2`. Diffed with the repo's own tool, `tools/library-engine-index.mjs` (a card is **loaded** when every table plays it: a definition plus scenarios in `game/engine/cards/`; `data/engine/support.json` agrees, 6,596 verified).

## 1. What is loaded

| Tier | Cards | Already loaded | Not loaded | of which easy | moderate | complex | candidate to promote |
|---|---:|---:|---:|---:|---:|---:|---:|
| T1 | 428 | 385 | **43** | 23 | 12 | 8 | 0 |
| T2 | 481 | 430 | **51** | 38 | 10 | 1 | 2 |
| T3 | 523 | 347 | **176** | 110 | 53 | 11 | 2 |
| T4 | 148 | 67 | **81** | 53 | 19 | 8 | 1 |
| **All** | 1,580 | 1,229 | **351** | 224 | 94 | 28 | 5 |

Every name resolved against the oracle data (0 misspelled, 0 not Commander legal). Full row-level list: `not-loaded-2026-11-28.csv`.

## 2. Complexity classes

| Class | Meaning | Engine change? | Effort pts |
|---|---|---|---:|
| **Promote** | The card compiler already translates it; review and promote | No | 0.5 |
| **Easy** | 1–2 unsupported sentences, all in constructs the engine already has | No: card JSON and scenarios only | 1 |
| **Moderate** | 3–4 sentences, or a thinly built mechanic (1–3 cards use it today: morph, kicker, discover, extra turn, coin flip…), or one heavier pattern (replacement, cast-from-zone, type change) | Small, inside one rules module | 2.5 |
| **Complex** | A mechanic no loaded card uses (strive, buyback, splice, miracle, outlast, intimidate, reconfigure, swampwalk), 2+ missing Forge-measured constructs, or 5+ sentences | Yes: a new rule plus breaks | 5 |

How it was scored: the tool's unsupported sentences per card; each mechanic keyword checked against how many of the 6,596 loaded cards already use it (0 = unbuilt, 1–3 = thin); and, for 156 cards, `missingFor()` on the Forge inventory. It is a triage, not a verdict: `game/tools/interaction-census.mjs --card` is still the first step on every card (AGENTS.md).

## 3. Run strategy

```
Wave 1  T1+T2   4 sessions in parallel  ──►  merge session: integrate, regenerate, CI, merge to main
                                                       │  (handoff rule: T3 waits until T1+T2 play)
Wave 2  T3+T4  10 sessions in parallel  ──►  merge session: integrate, regenerate, CI, merge to main
```

- **Why two waves in series.** The handoff forbids Tier 3 before Tiers 1–2 are playable, and two Wave-2 sessions reuse rules Wave 1 builds (kicker → W2-S09, strive → W2-S10). Wave 2 branches from `main` after Wave 1 merges.
- **Why parallel inside a wave is safe.** Card files never collide (one JSON pair per card). Engine work is owned: each new or thin mechanic is assigned to exactly one session per wave (checked: 0 collisions), and complex cards stay with their theme, the repo's "one rule, one lane" rule.
- **Equal length.** Wave 1 sessions are 40–41.5 points (20–26 cards); Wave 2 sessions are 43–45.5 points (23–29 cards). Easy cards top up the engine-heavy sessions so every session runs about the same time.
- **If 10 at once is too many for one merge session,** run Wave 2 as 2a (S01–S05) then 2b (S06–S10). There are no dependencies inside Wave 2, so any split works. Merge 2a before starting 2b only if you want smaller integrations.
- **Total:** 14 worker sessions and 1 merge session.

| Session | Tiers | Cards | Pts | Cmplx | Mod | Easy | Promote | Focus | New mechanics it owns |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| W1-S01 | T1+T2 | 20 | 40 | 3 | 6 | 9 | 2 | planeswalkers & multi-face + spells, draw, tutors | flip a coin, level up |
| W1-S02 | T1+T2 | 22 | 40 | 3 | 4 | 15 | 0 | stack, copies, counters, control + tokens, counters, sacrifice | buyback, kicker, morph |
| W1-S03 | T1+T2 | 26 | 40.5 | 1 | 7 | 18 | 0 | lands & mana + graveyard & recursion | blood token, splice |
| W1-S04 | T1+T2 | 26 | 41.5 | 2 | 5 | 19 | 0 | combat & equipment + tokens, counters, sacrifice | eminence, strive |
| W2-S01 | T3+T4 | 23 | 43.5 | 1 | 12 | 7 | 3 | spells, draw, tutors + candidate promotion | discover, soulbond |
| W2-S02 | T3+T4 | 23 | 43 | 2 | 8 | 13 | 0 | combat & equipment + graveyard & recursion | dethrone |
| W2-S03 | T3+T4 | 23 | 43 | 2 | 8 | 13 | 0 | stack, copies, counters, control + lands & mana | extra turn, vote |
| W2-S04 | T3+T4 | 27 | 45.5 | 2 | 7 | 18 | 0 | planeswalkers & multi-face + graveyard & recursion | none |
| W2-S05 | T3+T4 | 25 | 43.5 | 2 | 7 | 16 | 0 | planeswalkers & multi-face + graveyard & recursion | none |
| W2-S06 | T3+T4 | 26 | 43.5 | 1 | 9 | 16 | 0 | planeswalkers & multi-face + graveyard & recursion | none |
| W2-S07 | T3+T4 | 28 | 45 | 2 | 6 | 20 | 0 | graveyard & recursion + combat & equipment | intimidate |
| W2-S08 | T3+T4 | 26 | 43 | 2 | 6 | 18 | 0 | graveyard & recursion + combat & equipment | reconfigure, retrace, swampwalk |
| W2-S09 | T3+T4 | 27 | 45 | 3 | 4 | 20 | 0 | tokens, counters, sacrifice + spells, draw, tutors | devour, kicker, miracle, outlast |
| W2-S10 | T3+T4 | 29 | 44.5 | 2 | 5 | 22 | 0 | tokens, counters, sacrifice + combat & equipment | strive |

**Merge hotspots** (shared files several sessions may touch, which the merge session resolves once): `game/engine/cards/index.mjs` (`EMBLEM_RULES`, `TRIGGERS`; three walker sessions in Wave 2), `game/engine/rules/statics.mjs`, `rules/trigger.mjs`, `script/filter.mjs`, `game/engine/vocabulary.mjs` with `tests/engine-vocabulary.mjs`'s count and `docs/engine/PLAN.md` §12.2, `docs/engine/gameplay-gaps-2026-10-21.md` §4. Generated files are regenerated once at merge, never hand-merged: `definitions.mjs`, `support.json`, `coverage.md`, `catalog.md`, `engine-catalog.json`, the candidate store, the data inventory, the README suite count.

## 4. Merge-session prompt (paste once; it serves both waves)

```text
You are the integration session for the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix. Fourteen worker sessions load 351 cards in two waves (Wave 1: W1-S01..S04, Tiers 1-2; Wave 2: W2-S01..S10, Tiers 3-4). Workers push a branch claude/engine-load-1128-<id> and send you a hand-off message; they open no PR, run no GitHub CI and merge nothing. You do all of that.

1. Read AGENTS.md ("Lanes", "A handoff states four things", "Merging to main") and docs/engine/card-load-2026-10-23/README.md, "The merge: one integration, not six". Follow that procedure.
2. First commit docs/engine/card-load-2026-11-28/README.md (the plan you were given) on an integration branch claude/engine-load-1128-integration-w1 from origin/main.
3. For each wave, when every session of that wave has messaged you done: fetch each branch, merge them in session order with merge commits; resolve the hotspots (game/engine/cards/index.mjs EMBLEM_RULES/TRIGGERS, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs + tests/engine-vocabulary.mjs count + PLAN.md 12.2) keeping one implementation per rule and retargeting the other lane's breaks with anchors.py; regenerate every generated file once from the merged tree (engine-definitions --write, engine-coverage --write, card-compiler --write, engine-candidates --write, data inventory, README suite count).
4. Verify: check-cards 0 failed; engine-definitions/engine-coverage/data-inventory --check current; tests/engine-cards.mjs, card-waves.mjs, table-candidates.mjs, engine-interaction-census.mjs (baseline only shrinks), table-basics.mjs, data-integrity.mjs, feature-wiring.mjs, the engine suites and seeded room games; every breaks file missed: []; and `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-<id>.json` for every lane of the wave (it lists only cards a worker reported stopping on).
5. Push, open ONE draft PR per wave, subscribe to it, drive CI green, then merge per AGENTS.md "Merging to main". Report per tier: already loaded, added, and every card whose rules text the engine still cannot express (the handoff's step 5).
6. Wave 2 starts only after Wave 1 is on main. Tell Rob when to start it.
```

## 5. Worker-session prompts

Open each on `minorrob/mtg-deck-matrix` (it must be attached as the session's repository). Replace `<MERGE_SESSION_ID>` with the merge session's id. Attach `lane-<id>.json` from this folder, or let the session build it from the list in its prompt.

### W1-S01 · planeswalkers & multi-face + spells, draw, tutors (20 cards, 40 pts)

```text
You are worker session W1-S01 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 20 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): Canopy Tactician; Hard-Hitting Question
- Complex (new engine rule expected): Nissa, Who Shakes the World; Ral, Monsoon Mage // Ral, Leyline Prodigy; Jace, the Mind Sculptor
- Moderate (small engine change likely): Baral, Chief of Compliance; Garruk, Primal Hunter; Fleeting Reflection; Joraga Treespeaker; Staff of Domination; Ugin, the Spirit Dragon
- Easy (card JSON + scenarios only): Azami, Lady of Scrolls; Bonus Round; Galecaster Colossus; Mana Echoes; Juniper Order Ranger; Leaf-Crowned Visionary; Pet Avengers; Rith, Liberated Primeval; Wedding Announcement // Wedding Festivity

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S01.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S01","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s01.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s01.md.
2. Branch claude/engine-load-1128-w1-s01 from origin/main. Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes, draw and discard, cost changes, tutors and searches, untapping; and these mechanics, which no other session in your wave builds: flip a coin, level up. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S01.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s01` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W1-S02 · stack, copies, counters, control + tokens, counters, sacrifice (22 cards, 40 pts)

```text
You are worker session W1-S02 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 22 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Increasing Vengeance; Reiterate; Sea Gate Stormcaller
- Moderate (small engine change likely): Mind's Desire; Naru Meha, Master Wizard; Voidmage Prodigy; Birchlore Rangers
- Easy (card JSON + scenarios only): Harbinger of the Tides; Merchant Scroll; Naban, Dean of Iteration; Patron Wizard; Riptide Laboratory; Runaway Steam-Kin; Sea Gate Oracle; Solve the Equation; Basking Broodscale; Elvish Harbinger; Fling; Good-Fortune Unicorn; Herd Baloth; Ivy Lane Denizen; Scurry Oak

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S02.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S02","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s02.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s02.md.
2. Branch claude/engine-load-1128-w1-s02 from origin/main. Engine rules you own: counterspells, copies of spells and abilities, timing and casting restrictions, flash, gaining control; and these mechanics, which no other session in your wave builds: buyback, kicker, morph. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S02.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s02` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W1-S03 · lands & mana + graveyard & recursion (26 cards, 40.5 pts)

```text
You are worker session W1-S03 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 26 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Desperate Ritual
- Moderate (small engine change likely): Blood Fountain; Ni'Var Science Academy; Oracle of Tragedy; Sokenzan, Crucible of Defiance; Theorist's Sanctum; Flamekin Village; Gluttonous Guest
- Easy (card JSON + scenarios only): Bloodline Necromancer; Blue Sun's Zenith; Docent of Perfection; Expansion // Explosion; Goblin Sharpshooter; Snapcaster Mage; Spellseeker; Turnabout; Vedalken Aethermage; Cantankerous Keepers; D'Vana Tendi, Optimistic Ensign; Desolation of Smaug; Glorybringer; Grafted Exoskeleton; Leader's Talent; New Generation's Technique; Savage Ventmaw; Two-Handed Axe

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S03.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S03","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s03.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s03.md.
2. Branch claude/engine-load-1128-w1-s03 from origin/main. Engine rules you own: land types and abilities, mana abilities and rituals, mana doubling, landcycling, returning cards from graveyards, dies/leaves triggers, mill, recursion, graveyard replacements; and these mechanics, which no other session in your wave builds: blood token, splice. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S03.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s03` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W1-S04 · combat & equipment + tokens, counters, sacrifice (26 cards, 41.5 pts)

```text
You are worker session W1-S04 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 26 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Inalla, Archmage Ritualist; Twinflame
- Moderate (small engine change likely): Retrofitter Foundry; Stonybrook Banneret; Combat Celebrant; Hexplate Wallbreaker; World at War
- Easy (card JSON + scenarios only): Adeliz, the Cinder Wind; Sage of Fables; Assault Strobe; Deanna Troi, Psychic Counsel; Dwynen, Gilt-Leaf Daen; Elvish Clancaller; Embercleave; End-Raze Forerunners; Gathering Place; Glimpse of Nature; Hall of the Bandit Lord; Heritage Druid; Nettle Sentinel; Regal Force; Sword of Fire and Ice; Sword of Truth and Justice; Tenza, Godo's Maul; Unleash Fury; Wirewood Channeler

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S04.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S04","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s04.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s04.md.
2. Branch claude/engine-load-1128-w1-s04 from origin/main. Engine rules you own: token creation, +1/+1 and other counters, sacrifice outlets, anthems, attack and block triggers, evasion and protection, Equipment, damage redirection, extra combats; and these mechanics, which no other session in your wave builds: eminence, strive. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S04.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s04` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S01 · spells, draw, tutors + candidate promotion (23 cards, 43.5 pts)

```text
You are worker session W2-S01 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 23 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): Mugato; Topiary Panther; Muddle the Mixture
- Complex (new engine rule expected): Deadeye Navigator
- Moderate (small engine change likely): Burgeoning; Comeuppance; Elven Raft-Steerer; Pantlaza, Sun-Favored; Rocket Launcher; Shuri, Wakandan Inventor; Temple Altisaur; U.S.S. Enterprise-D, Galaxy-Class; Retreat to Coralhelm; Runic Armasaur; Semblance Anvil; Trumpeting Carnosaur
- Easy (card JSON + scenarios only): Apex Altisaur; Darkest Hour; Embermouth Sentinel; Gadwick, the Wizened; Thunderherd Migration; Tribute Mage; Walking Atlas

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S01.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S01","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s01.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s01.md.
2. Branch claude/engine-load-1128-w2-s01 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: draw and discard, cost changes, tutors and searches, untapping; and these mechanics, which no other session in your wave builds: discover, soulbond. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S01.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s01` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S02 · combat & equipment + graveyard & recursion (23 cards, 43 pts)

```text
You are worker session W2-S02 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 23 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Titan of Industry; Bonehoard Dracosaur
- Moderate (small engine change likely): Akiri, Fearless Voyager; Bruenor Battlehammer; Klauth, Unrivaled Ancient; Kogla, the Titan Ape; Spore Frog; Palani's Hatcher; Treasonous Ogre; Zacama, Primal Calamity
- Easy (card JSON + scenarios only): Neoform; Noose Constrictor; Novice Inspector; Oblivion Crown; Quicksilver Amulet; Seeker of Skybreak; Stroke of Genius; Sylvan Reclamation; World Shaper; Atzocan Seer; Conjurer's Bauble; Faith's Reward; Razaketh, the Foulblooded

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S02.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S02","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s02.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s02.md.
2. Branch claude/engine-load-1128-w2-s02 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: attack and block triggers, evasion and protection, Equipment, damage redirection, extra combats; and these mechanics, which no other session in your wave builds: dethrone. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S02.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s02` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S03 · stack, copies, counters, control + lands & mana (23 cards, 43 pts)

```text
You are worker session W2-S03 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 23 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Expropriate; Necromancy
- Moderate (small engine change likely): Confusticate and Bebother; Grand Architect; Kinnan, Bonder Prodigy; Staff of Compleation; Wanderwine Prophets; We Say Thee Nay!; Blast Zone; Nissa, Resurgent Animist
- Easy (card JSON + scenarios only): Blighted Woodland; Hydraulic Helper; Pili-Pala; Ral's Reinforcements; Saurian Explorer; Selesnya Guildmage; Song of the Worldsoul; Tendershoot Dryad; Feather, the Redeemed; Jarad's Orders; Leonin Relic-Warder; Metalwork Colossus; Swarm Intelligence

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S03.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S03","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s03.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s03.md.
2. Branch claude/engine-load-1128-w2-s03 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: counterspells, copies of spells and abilities, timing and casting restrictions, flash, gaining control, land types and abilities, mana abilities and rituals, mana doubling, landcycling; and these mechanics, which no other session in your wave builds: extra turn, vote. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S03.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s03` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S04 · planeswalkers & multi-face + graveyard & recursion (27 cards, 45.5 pts)

```text
You are worker session W2-S04 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 27 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Chandra, Torch of Defiance; Vivien Reid
- Moderate (small engine change likely): Dack Fayden; Garruk, Cursed Huntsman; Karn Liberated; Nicol Bolas, Dragon-God; Saheeli, Sublime Artificer; Tamiyo, Collector of Tales; Venser, the Sojourner
- Easy (card JSON + scenarios only): Basri's Lieutenant; Beorn, Reluctant Host // Till and Tend; Chromatic Star; Cruel Truths; Deeproot Wayfinder; Duskwatch Recruiter; Elspeth, Knight-Errant; Halvar, God of Battle // Sword of the Realms; Nether Traitor; Open the Vaults; Phyrexian Reclamation; Putrid Imp; Forerunner of the Empire; Kinjalli's Caller; Knight of the Stampede; Kodama of the East Tree; Oath of Ajani; Oath of Gideon

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S04.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S04","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s04.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s04.md.
2. Branch claude/engine-load-1128-w2-s04 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S04.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s04` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S05 · planeswalkers & multi-face + graveyard & recursion (25 cards, 43.5 pts)

```text
You are worker session W2-S05 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 25 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Jace, Wielder of Mysteries; Wrenn and Seven
- Moderate (small engine change likely): Daretti, Scrap Savant; Kaya the Inexorable; Sorin, Lord of Innistrad; Teferi, Master of Time; Gideon Blackblade; Primal Amulet // Primal Wellspring; Vivien, Monsters' Advocate
- Easy (card JSON + scenarios only): Exhume; Federation Resupply; Gaea's Blessing; Golgari Findbroker; Legion's Landing // Adanto, the First Fort; Monster Manual // Zoological Study; Ragamuffin Raptor; Roar of Reclamation; Spine of Ish Sah; Temporal Conqueror; The Binding of the Titans; The Birth of Meletis; Otepec Huntmaster; Sakura-Tribe Scout; Skyshroud Ranger; Tatyova, Steward of Tides

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S05.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S05","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s05.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s05.md.
2. Branch claude/engine-load-1128-w2-s05 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S05.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s05` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S06 · planeswalkers & multi-face + graveyard & recursion (26 cards, 43.5 pts)

```text
You are worker session W2-S06 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 26 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Sarkhan, Fireblood
- Moderate (small engine change likely): Chandra, Awakened Inferno; Fighter Class; Liliana of the Veil; Ral, Storm Conduit; Sorin, Vengeful Bloodlord; Tezzeret the Seeker; Vraska, Golgari Queen; Ajani, Mentor of Heroes; Gideon, Ally of Zendikar
- Easy (card JSON + scenarios only): Henchbots; Hoarding Dragon; Kitsune's Technique; Lord of Extinction; Terastodon; Teysa, Orzhov Scion; The Ooze; Thranduil, Sindarin Liege // Silvan Rally; Tony Stark // The Invincible Iron Man; Vindictive Vampire; Zada, Hedron Grinder; Basri Ket; Nissa, Ascended Animist; Pyromancer's Goggles; Ranger-Captain of Eos; Roil Elemental

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S06.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S06","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s06.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s06.md.
2. Branch claude/engine-load-1128-w2-s06 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S06.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s06` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S07 · graveyard & recursion + combat & equipment (28 cards, 45 pts)

```text
You are worker session W2-S07 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 28 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Mikaeus, the Unhallowed; Nim Deathmantle
- Moderate (small engine change likely): Damage Control Crew; Epic Experiment; Forge Anew; Karador, Ghost Chieftain; Puppet Crafting; Underrealm Lich
- Easy (card JSON + scenarios only): Crested Sunmare; Deploy to the Front; Emmara, Soul of the Accord; Finale of Glory; Maul of the Skyclaves; Pathbreaker Ibex; Raging Swordtooth; Regisaur Alpha; Skirge Familiar; Urban Evolution; Wirewood Lodge; Wooded Bastion; Battle Cry Goblin; Breath of Fury; Elvish Champion; Forth Eorlingas!; Goblin King; Heat Shimmer; Kuldotha Forgemaster; Oswald Fiddlebender

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S07.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S07","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s07.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s07.md.
2. Branch claude/engine-load-1128-w2-s07 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: returning cards from graveyards, dies/leaves triggers, mill, recursion, graveyard replacements; and these mechanics, which no other session in your wave builds: intimidate. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S07.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s07` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S08 · graveyard & recursion + combat & equipment (26 cards, 43 pts)

```text
You are worker session W2-S08 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 26 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Lion Sash; Sheoldred, Whispering One
- Moderate (small engine change likely): Genesis Wave; Meren of Clan Nel Toth; Silvan Reveler; Worm Harvest; Dance of the Dead; Fiend Hunter
- Easy (card JSON + scenarios only): Futurist Forge; Hornet Queen; Lady Octopus, Inspired Inventor; Mikey & Leo, Chaos & Order; Shifting Ceratops; Sting, Bilbo's Sword; Stonehewer Giant; Stormbreath Dragon; Chromatic Sphere; Galadhrim Ambush; Gishath, Sun's Avatar; Hellrider; Krark-Clan Ironworks; Legion Loyalist; Phyrexia's Core; Summer Bloom; Triplicate Titan; Wurmcoil Engine

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S08.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S08","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s08.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s08.md.
2. Branch claude/engine-load-1128-w2-s08 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: returning cards from graveyards, dies/leaves triggers, mill, recursion, graveyard replacements; and these mechanics, which no other session in your wave builds: reconfigure, retrace, swampwalk. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S08.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s08` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S09 · tokens, counters, sacrifice + spells, draw, tutors (27 cards, 45 pts)

```text
You are worker session W2-S09 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 27 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Abzan Falconer; Rite of Replication; Entreat the Angels
- Moderate (small engine change likely): Luminarch Ascension; Mycoloth; Regna, the Redeemer; Urza's Bauble
- Easy (card JSON + scenarios only): Jaya's Immolating Inferno; Magnetic Snuffler; Mizzix of the Izmagnus; Mnemonic Wall; Multani, Yavimaya's Avatar; Mycosynth Wellspring; Oath of Jace; Oberth-Class Starship; Thrakkus the Butcher; Triumph of the Hordes; Trostani, Selesnya's Voice; Urza's Ruinous Blast; Vexing Drone; Vorinclex, Voice of Hunger; Wakening Sun's Avatar; Whir of Invention; Wild Mongrel; Zopandrel, Hunger Dominus; Coat of Arms; Elvish Promenade

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S09.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S09","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s09.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s09.md.
2. Branch claude/engine-load-1128-w2-s09 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: token creation, +1/+1 and other counters, sacrifice outlets, anthems; and these mechanics, which no other session in your wave builds: devour, kicker, miracle, outlast. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S09.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s09` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S10 · tokens, counters, sacrifice + combat & equipment (29 cards, 44.5 pts)

```text
You are worker session W2-S10 of the CrankMagic card load of 2026-11-28 on minorrob/mtg-deck-matrix: 29 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Gearbane Orangutan; Call the Coppercoats
- Moderate (small engine change likely): Eldritch Evolution; Magma Opus; Ravenous Amulet; Birthing Pod; Savage Stomp
- Easy (card JSON + scenarios only): Action News Crew; Antagonist Incorporator; Bane of Progress; Batterskull; Beorn's Hospitality; Bloodforged Battle-Axe; Camaraderie; Dragonlord Atarka; Hydra Omnivore; Hydroid Krasis; Iron Hills Blacksmith; Kaldra Compleat; The Scarlet Witch; Throne of the God-Pharaoh; Ulvenwald Hydra; Unsparing Boltcaster; Myr Moonvessel; Pia and Kiran Nalaar; Protean Hulk; Reshape; Salvager of Ruin; Second Sunrise

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S10.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S10","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s10.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s10.md.
2. Branch claude/engine-load-1128-w2-s10 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: token creation, +1/+1 and other counters, sacrifice outlets, anthems; and these mechanics, which no other session in your wave builds: strive. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S10.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s10` (no PR). Then send_message to <MERGE_SESSION_ID> with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```
