# CrankMagic card load, 2026-11-28: gap analysis and session plan

Source: `crankmagic-engine-card-load-handoff-2026-11-28.md` (Trey's MtG, Drive), 1,580 cards. Engine: `CrankHub/crankmagic` `main` @ `fa7091a2` (2026-11-26). Diffed with the repo's own tool, `tools/library-engine-index.mjs` (a card is **loaded** when every table plays it: a definition plus scenarios in `game/engine/cards/`; `data/engine/support.json` agrees, 6,596 verified).

## 1. What is loaded

| Tier | Cards | Already loaded | Not loaded | of which easy | moderate | complex | candidate to promote |
|---|---:|---:|---:|---:|---:|---:|---:|
| T1 | 428 | 385 | **43** | 25 | 12 | 6 | 0 |
| T2 | 481 | 430 | **51** | 39 | 9 | 1 | 2 |
| T3 | 523 | 347 | **176** | 115 | 51 | 8 | 2 |
| T4 | 148 | 67 | **81** | 59 | 15 | 6 | 1 |
| **All** | 1,580 | 1,229 | **351** | 238 | 87 | 21 | 5 |

Every name resolved against the oracle data (0 misspelled, 0 not Commander legal). Full row-level list: `not-loaded-2026-11-28.csv`.

## 2. Complexity classes

| Class | Meaning | Engine change? | Effort pts |
|---|---|---|---:|
| **Promote** | The card compiler already translates it; review and promote | No | 0.5 |
| **Easy** | 1–2 unsupported sentences, all in constructs the engine already has | No: card JSON and scenarios only | 1 |
| **Moderate** | 3–4 sentences, or a thinly built mechanic (1–3 cards use it today: morph, kicker, discover, extra turn, coin flip…), or one heavier pattern (replacement, cast-from-zone, type change) | Small, inside one rules module | 2.5 |
| **Complex** | A mechanic no loaded card uses (strive, buyback, splice, miracle, outlast, intimidate, reconfigure, swampwalk), or 5+ unsupported sentences | Yes: a new rule plus breaks | 5 |

How it was scored, from CrankMagic's own engine only: the unsupported sentences the card compiler reports per card, and each mechanic checked against how many of the engine's 6,596 loaded card definitions already use it (0 = unbuilt, 1–3 = thin). It is a triage, not a verdict: `game/tools/interaction-census.mjs --card` is still the first step on every card (AGENTS.md).

## Linear: where the engine build stands

- **ROB-85** Card load program (In Progress) and **ROB-93** waves 4d onward: this load is the next wave of both. Prior loads it follows: ROB-541 (Upgrade map), ROB-540 (Ninja), ROB-531, ROB-530, ROB-441 (Master Table column AL).
- **ROB-83** Rules constructs backlog: retrace is still unbuilt and is owned here by the session holding Worm Harvest. Several items it lists as blocked are already loaded in code (Sylvan Library, Birgi, Emry, Teferi, Mage of Zhalfir, Cunning Wish, Boromir): the issue is stale.
- **ROB-445 / ROB-446** (Rakdos copy family, soulbond; both Todo): stale. Delina, Mirror March and Mirage Phalanx are loaded. Close or update them at merge.
- **ROB-300** compiler template bugs (23 held-back candidates): not touched; the 5 candidates here are reviewed by hand before promotion.
- **ROB-280** Retire Forge (Todo): this plan uses nothing Forge-derived.
- Open engine-lane work that could collide (Todo, not started): ROB-443/444 (legend rule, Rakdos 12), ROB-314/325 (battle contracts). None of the 351 cards needs them.

## 3. Run strategy

```
Wave 1  T1+T2   4 sessions in parallel  ──►  merge session: integrate, regenerate, CI, merge to main
                                                       │  (handoff rule: T3 waits until T1+T2 play)
Wave 2  T3+T4  10 sessions in parallel  ──►  merge session: integrate, regenerate, CI, merge to main
```

- **Why two waves in series.** The handoff forbids Tier 3 before Tiers 1–2 are playable, and two Wave-2 sessions reuse rules Wave 1 builds (kicker and strive → W2-S10). Wave 2 branches from `main` after Wave 1 merges.
- **Why parallel inside a wave is safe.** Card files never collide (one JSON pair per card). Engine work is owned: each new or thin mechanic is assigned to exactly one session per wave (checked: 0 collisions), and complex cards stay with their theme, the repo's "one rule, one lane" rule.
- **Equal length.** Wave 1 sessions are 37–39 points (22–25 cards); Wave 2 sessions are 40–41.5 points (24–28 cards). Easy cards top up the engine-heavy sessions so every session runs about the same time.
- **If 10 at once is too many for one merge session,** run Wave 2 as 2a (S01–S05) then 2b (S06–S10). There are no dependencies inside Wave 2, so any split works. Merge 2a before starting 2b only if you want smaller integrations.
- **Total:** 14 worker sessions and 1 merge session.

| Session | Tiers | Cards | Pts | Cmplx | Mod | Easy | Promote | Focus | New mechanics it owns |
|---|---|---:|---:|---:|---:|---:|---:|---|---|
| W1-S01 | T1+T2 | 22 | 39 | 2 | 6 | 14 | 0 | planeswalkers & multi-face + spells, draw, tutors | flip a coin, level up |
| W1-S02 | T1+T2 | 23 | 37.5 | 2 | 5 | 14 | 2 | stack, copies, counters, control + lands & mana | buyback, kicker, morph |
| W1-S03 | T1+T2 | 24 | 37 | 1 | 6 | 17 | 0 | lands & mana + combat & equipment | splice |
| W1-S04 | T1+T2 | 25 | 39 | 2 | 4 | 19 | 0 | tokens, counters, sacrifice + graveyard & recursion | blood token, eminence, strive |
| W2-S01 | T3+T4 | 24 | 41 | 2 | 6 | 16 | 0 | graveyard & recursion + tokens, counters, sacrifice | intimidate, retrace |
| W2-S02 | T3+T4 | 24 | 41 | 2 | 6 | 16 | 0 | planeswalkers & multi-face + graveyard & recursion | none |
| W2-S03 | T3+T4 | 25 | 41 | 1 | 8 | 16 | 0 | planeswalkers & multi-face + graveyard & recursion | none |
| W2-S04 | T3+T4 | 25 | 41 | 1 | 8 | 16 | 0 | planeswalkers & multi-face + spells, draw, tutors | none |
| W2-S05 | T3+T4 | 26 | 40.5 | 1 | 8 | 14 | 3 | stack, copies, counters, control + lands & mana | extra turn, vote |
| W2-S06 | T3+T4 | 27 | 41.5 | 1 | 7 | 19 | 0 | combat & equipment + spells, draw, tutors | dethrone |
| W2-S07 | T3+T4 | 26 | 41.5 | 2 | 5 | 19 | 0 | graveyard & recursion + combat & equipment | reconfigure, swampwalk |
| W2-S08 | T3+T4 | 28 | 41.5 | 0 | 9 | 19 | 0 | spells, draw, tutors + combat & equipment | discover, soulbond |
| W2-S09 | T3+T4 | 26 | 41.5 | 2 | 5 | 19 | 0 | tokens, counters, sacrifice + combat & equipment | devour, miracle, outlast |
| W2-S10 | T3+T4 | 26 | 40 | 2 | 4 | 20 | 0 | tokens, counters, sacrifice + combat & equipment | kicker, strive |

**Merge hotspots** (shared files several sessions may touch, which the merge session resolves once): `game/engine/cards/index.mjs` (`EMBLEM_RULES`, `TRIGGERS`; three walker sessions in Wave 2), `game/engine/rules/statics.mjs`, `rules/trigger.mjs`, `script/filter.mjs`, `game/engine/vocabulary.mjs` with `tests/engine-vocabulary.mjs`'s count and `docs/engine/PLAN.md` §12.2, `docs/engine/gameplay-gaps-2026-10-21.md` §4. Generated files are regenerated once at merge, never hand-merged: `definitions.mjs`, `support.json`, `coverage.md`, `catalog.md`, `engine-catalog.json`, the candidate store, the data inventory, the README suite count.

## 4. Merge-session prompt (paste once; it serves both waves)

```text
You are the integration session for the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic. Fourteen worker sessions load 351 cards in two waves (Wave 1: W1-S01..S04, Tiers 1-2; Wave 2: W2-S01..S10, Tiers 3-4). Workers push a branch claude/engine-load-1128-<id> and send you a hand-off message; they open no PR, run no GitHub CI and merge nothing. You do all of that.

0. Linear: open one issue per wave in project "Play any Commander-legal deck", label Claude · Engine, shaped like ROB-541 ("Card load, Trey's Master Table handoff 2026-11-28, Wave N: <n> cards"), and give its id to Rob for the worker prompts. Wave 2's issue also closes or updates the stale ones: ROB-445 (Delina and Mirror March are already loaded), ROB-446 (soulbond is built; Mirage Phalanx is loaded), and ROB-83's checked-off items (Sylvan Library, Birgi, Emry, Teferi, Mage of Zhalfir, Cunning Wish, Boromir are loaded). ROB-83 retrace is built here by the session that owns it.
1. Read AGENTS.md ("Lanes", "A handoff states four things", "Merging to main") and docs/engine/card-load-2026-10-23/README.md, "The merge: one integration, not six". Follow that procedure.
2. First commit docs/engine/card-load-2026-11-28/README.md (the plan you were given) on an integration branch claude/engine-load-1128-integration-w1 from origin/main.
3. For each wave, when every session of that wave has messaged you done: fetch each branch, merge them in session order with merge commits; resolve the hotspots (game/engine/cards/index.mjs EMBLEM_RULES/TRIGGERS, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs + tests/engine-vocabulary.mjs count + PLAN.md 12.2) keeping one implementation per rule and retargeting the other lane's breaks with anchors.py; regenerate every generated file once from the merged tree (engine-definitions --write, engine-coverage --write, card-compiler --write, engine-candidates --write, data inventory, README suite count).
4. Verify: check-cards 0 failed; engine-definitions/engine-coverage/data-inventory --check current; tests/engine-cards.mjs, card-waves.mjs, table-candidates.mjs, engine-interaction-census.mjs (baseline only shrinks), table-basics.mjs, data-integrity.mjs, feature-wiring.mjs, the engine suites and seeded room games; every breaks file missed: []; and `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-<id>.json` for every lane of the wave (it lists only cards a worker reported stopping on).
5. Push, open ONE draft PR per wave, subscribe to it, drive CI green, then merge per AGENTS.md "Merging to main". Report per tier: already loaded, added, and every card whose rules text the engine still cannot express (the handoff's step 5).
6. Wave 2 starts only after Wave 1 is on main. Tell Rob when to start it.
```

## 5. Worker-session prompts

Open each on `CrankHub/crankmagic` (attached as the session's repository, with push access). Replace `<MERGE_SESSION_ID>` with the merge session's id and `<LINEAR_ISSUE>` with the wave's Linear issue the merge session opens. Attach `lane-<id>.json` from this folder, or let the session build it from the list in its prompt.

### W1-S01 · planeswalkers & multi-face + spells, draw, tutors (22 cards, 39 pts)

```text
You are worker session W1-S01 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 22 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Nissa, Who Shakes the World; Jace, the Mind Sculptor
- Moderate (small engine change likely): Garruk, Primal Hunter; Ral, Monsoon Mage // Ral, Leyline Prodigy; Fleeting Reflection; Joraga Treespeaker; Staff of Domination; Ugin, the Spirit Dragon
- Easy (card JSON + scenarios only): Azami, Lady of Scrolls; Baral, Chief of Compliance; Bonus Round; Docent of Perfection; Expansion // Explosion; Galecaster Colossus; Mana Echoes; Merchant Scroll; Naban, Dean of Iteration; Sea Gate Oracle; Leader's Talent; Two-Handed Axe; Unleash Fury; Wedding Announcement // Wedding Festivity

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S01.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S01","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s01.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s01.md.
2. Branch claude/engine-load-1128-w1-s01 from origin/main. Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes, draw and discard, cost changes, tutors and searches, untapping; and these mechanics, which no other session in your wave builds: flip a coin, level up. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S01.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s01` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W1-S02 · stack, copies, counters, control + lands & mana (23 cards, 37.5 pts)

```text
You are worker session W1-S02 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 23 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): Canopy Tactician; Hard-Hitting Question
- Complex (new engine rule expected): Reiterate; Sea Gate Stormcaller
- Moderate (small engine change likely): Increasing Vengeance; Mind's Desire; Naru Meha, Master Wizard; Voidmage Prodigy; Birchlore Rangers
- Easy (card JSON + scenarios only): Harbinger of the Tides; Patron Wizard; Riptide Laboratory; Runaway Steam-Kin; Basking Broodscale; Elvish Harbinger; Fling; Gathering Place; Good-Fortune Unicorn; Hall of the Bandit Lord; Herd Baloth; Heritage Druid; Ivy Lane Denizen; Wirewood Channeler

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S02.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S02","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s02.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s02.md.
2. Branch claude/engine-load-1128-w1-s02 from origin/main. Engine rules you own: counterspells, copies of spells and abilities, timing and casting restrictions, flash, gaining control; and these mechanics, which no other session in your wave builds: buyback, kicker, morph. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S02.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s02` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W1-S03 · lands & mana + combat & equipment (24 cards, 37 pts)

```text
You are worker session W1-S03 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 24 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Desperate Ritual
- Moderate (small engine change likely): Ni'Var Science Academy; Sokenzan, Crucible of Defiance; Theorist's Sanctum; Flamekin Village; Hexplate Wallbreaker; World at War
- Easy (card JSON + scenarios only): Solve the Equation; Spellseeker; Stonybrook Banneret; Turnabout; Vedalken Aethermage; Assault Strobe; Combat Celebrant; Dwynen, Gilt-Leaf Daen; Juniper Order Ranger; Leaf-Crowned Visionary; New Generation's Technique; Pet Avengers; Rith, Liberated Primeval; Savage Ventmaw; Sword of Fire and Ice; Sword of Truth and Justice; Tenza, Godo's Maul

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S03.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S03","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s03.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s03.md.
2. Branch claude/engine-load-1128-w1-s03 from origin/main. Engine rules you own: land types and abilities, mana abilities and rituals, mana doubling, landcycling, attack and block triggers, evasion and protection, Equipment, damage redirection, extra combats; and these mechanics, which no other session in your wave builds: splice. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S03.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s03` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W1-S04 · tokens, counters, sacrifice + graveyard & recursion (25 cards, 39 pts)

```text
You are worker session W1-S04 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 25 cards from Rob's handoff (T1+T2), one of 4 parallel sessions in Wave 1. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Inalla, Archmage Ritualist; Twinflame
- Moderate (small engine change likely): Blood Fountain; Oracle of Tragedy; Retrofitter Foundry; Gluttonous Guest
- Easy (card JSON + scenarios only): Adeliz, the Cinder Wind; Bloodline Necromancer; Blue Sun's Zenith; Goblin Sharpshooter; Sage of Fables; Snapcaster Mage; Cantankerous Keepers; D'Vana Tendi, Optimistic Ensign; Deanna Troi, Psychic Counsel; Desolation of Smaug; Elvish Clancaller; Embercleave; End-Raze Forerunners; Glimpse of Nature; Glorybringer; Grafted Exoskeleton; Nettle Sentinel; Regal Force; Scurry Oak

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W1-S04.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W1-S04","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w1-s04.py; your waves sheet is docs/engine/waves/2026-11-28-w1-s04.md.
2. Branch claude/engine-load-1128-w1-s04 from origin/main. Engine rules you own: token creation, +1/+1 and other counters, sacrifice outlets, anthems, returning cards from graveyards, dies/leaves triggers, mill, recursion, graveyard replacements; and these mechanics, which no other session in your wave builds: blood token, eminence, strive. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W1-S04.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w1-s04` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S01 · graveyard & recursion + tokens, counters, sacrifice (24 cards, 41 pts)

```text
You are worker session W2-S01 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 24 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Mikaeus, the Unhallowed; Nim Deathmantle
- Moderate (small engine change likely): Damage Control Crew; Epic Experiment; Genesis Wave; Meren of Clan Nel Toth; Silvan Reveler; Worm Harvest
- Easy (card JSON + scenarios only): Basri's Lieutenant; Chromatic Star; Crested Sunmare; Cruel Truths; Deeproot Wayfinder; Deploy to the Front; Emmara, Soul of the Accord; Finale of Glory; Feather, the Redeemed; Fiend Hunter; Jarad's Orders; Leonin Relic-Warder; Nissa, Ascended Animist; Oath of Ajani; Oath of Gideon; Primal Amulet // Primal Wellspring

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S01.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S01","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s01.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s01.md.
2. Branch claude/engine-load-1128-w2-s01 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: returning cards from graveyards, dies/leaves triggers, mill, recursion, graveyard replacements; and these mechanics, which no other session in your wave builds: intimidate, retrace. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S01.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s01` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S02 · planeswalkers & multi-face + graveyard & recursion (24 cards, 41 pts)

```text
You are worker session W2-S02 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 24 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Chandra, Torch of Defiance; Wrenn and Seven
- Moderate (small engine change likely): Garruk, Cursed Huntsman; Jace, Wielder of Mysteries; Liliana of the Veil; Saheeli, Sublime Artificer; Tamiyo, Collector of Tales; Venser, the Sojourner
- Easy (card JSON + scenarios only): Beorn, Reluctant Host // Till and Tend; Duskwatch Recruiter; Elspeth, Knight-Errant; Fighter Class; Futurist Forge; Henchbots; Hoarding Dragon; Hornet Queen; Kitsune's Technique; Lady Octopus, Inspired Inventor; Lord of Extinction; Mikey & Leo, Chaos & Order; Metalwork Colossus; Myr Moonvessel; Protean Hulk; Salvager of Ruin

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S02.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S02","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s02.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s02.md.
2. Branch claude/engine-load-1128-w2-s02 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S02.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s02` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S03 · planeswalkers & multi-face + graveyard & recursion (25 cards, 41 pts)

```text
You are worker session W2-S03 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 25 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Sarkhan, Fireblood
- Moderate (small engine change likely): Dack Fayden; Karn Liberated; Nicol Bolas, Dragon-God; Sorin, Lord of Innistrad; Teferi, Master of Time; Ajani, Mentor of Heroes; Gideon Blackblade; Vivien, Monsters' Advocate
- Easy (card JSON + scenarios only): Halvar, God of Battle // Sword of the Realms; Legion's Landing // Adanto, the First Fort; Magnetic Snuffler; Mnemonic Wall; Monster Manual // Zoological Study; Multani, Yavimaya's Avatar; Mycosynth Wellspring; Neoform; Noose Constrictor; Novice Inspector; Oblivion Crown; The Binding of the Titans; Chromatic Sphere; Krark-Clan Ironworks; Nissa, Resurgent Animist; Phyrexia's Core

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S03.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S03","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s03.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s03.md.
2. Branch claude/engine-load-1128-w2-s03 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S03.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s03` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S04 · planeswalkers & multi-face + spells, draw, tutors (25 cards, 41 pts)

```text
You are worker session W2-S04 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 25 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Vivien Reid
- Moderate (small engine change likely): Chandra, Awakened Inferno; Daretti, Scrap Savant; Kaya the Inexorable; Ral, Storm Conduit; Sorin, Vengeful Bloodlord; Tezzeret the Seeker; Vraska, Golgari Queen; Gideon, Ally of Zendikar
- Easy (card JSON + scenarios only): Gadwick, the Wizened; Jaya's Immolating Inferno; Mizzix of the Izmagnus; Nether Traitor; Oath of Jace; Open the Vaults; Phyrexian Reclamation; Putrid Imp; The Birth of Meletis; Thranduil, Sindarin Liege // Silvan Rally; Tony Stark // The Invincible Iron Man; Wakening Sun's Avatar; Whir of Invention; Basri Ket; Forerunner of the Empire; Kinjalli's Caller

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S04.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S04","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s04.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s04.md.
2. Branch claude/engine-load-1128-w2-s04 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S04.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s04` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S05 · stack, copies, counters, control + lands & mana (26 cards, 40.5 pts)

```text
You are worker session W2-S05 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 26 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): Mugato; Topiary Panther; Muddle the Mixture
- Complex (new engine rule expected): Expropriate
- Moderate (small engine change likely): Confusticate and Bebother; Grand Architect; Kinnan, Bonder Prodigy; Staff of Compleation; Wanderwine Prophets; We Say Thee Nay!; Blast Zone; Necromancy
- Easy (card JSON + scenarios only): Blighted Woodland; Hydraulic Helper; Pili-Pala; Ragamuffin Raptor; Roar of Reclamation; Saurian Explorer; Spine of Ish Sah; Temporal Conqueror; Zada, Hedron Grinder; Pyromancer's Goggles; Ranger-Captain of Eos; Roil Elemental; Summer Bloom; Swarm Intelligence

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S05.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S05","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s05.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s05.md.
2. Branch claude/engine-load-1128-w2-s05 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: counterspells, copies of spells and abilities, timing and casting restrictions, flash, gaining control, land types and abilities, mana abilities and rituals, mana doubling, landcycling; and these mechanics, which no other session in your wave builds: extra turn, vote. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S05.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s05` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S06 · combat & equipment + spells, draw, tutors (27 cards, 41.5 pts)

```text
You are worker session W2-S06 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 27 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Titan of Industry
- Moderate (small engine change likely): Akiri, Fearless Voyager; Klauth, Unrivaled Ancient; Kogla, the Titan Ape; Bonehoard Dracosaur; Palani's Hatcher; Treasonous Ogre; Zacama, Primal Calamity
- Easy (card JSON + scenarios only): Dragonlord Atarka; Hydra Omnivore; Hydroid Krasis; Iron Hills Blacksmith; Oberth-Class Starship; Quicksilver Amulet; Seeker of Skybreak; Stroke of Genius; Trostani, Selesnya's Voice; Wild Mongrel; Coat of Arms; Elvish Champion; Elvish Promenade; Forth Eorlingas!; Galadhrim Ambush; Gishath, Sun's Avatar; Hellrider; Legion Loyalist; Razaketh, the Foulblooded

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S06.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S06","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s06.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s06.md.
2. Branch claude/engine-load-1128-w2-s06 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: attack and block triggers, evasion and protection, Equipment, damage redirection, extra combats; and these mechanics, which no other session in your wave builds: dethrone. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S06.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s06` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S07 · graveyard & recursion + combat & equipment (26 cards, 41.5 pts)

```text
You are worker session W2-S07 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 26 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Lion Sash; Sheoldred, Whispering One
- Moderate (small engine change likely): Forge Anew; Karador, Ghost Chieftain; Puppet Crafting; Underrealm Lich; Dance of the Dead
- Easy (card JSON + scenarios only): Exhume; Federation Resupply; Gaea's Blessing; Golgari Findbroker; Regisaur Alpha; Shifting Ceratops; Spore Frog; Sting, Bilbo's Sword; Sylvan Reclamation; Temple Altisaur; The Scarlet Witch; Throne of the God-Pharaoh; Goblin King; Heat Shimmer; Kuldotha Forgemaster; Oswald Fiddlebender; Second Sunrise; Triplicate Titan; Wurmcoil Engine

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S07.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S07","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s07.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s07.md.
2. Branch claude/engine-load-1128-w2-s07 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: returning cards from graveyards, dies/leaves triggers, mill, recursion, graveyard replacements; and these mechanics, which no other session in your wave builds: reconfigure, swampwalk. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S07.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s07` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S08 · spells, draw, tutors + combat & equipment (28 cards, 41.5 pts)

```text
You are worker session W2-S08 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 28 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): none
- Moderate (small engine change likely): Comeuppance; Deadeye Navigator; Elven Raft-Steerer; Pantlaza, Sun-Favored; Rocket Launcher; Shuri, Wakandan Inventor; U.S.S. Enterprise-D, Galaxy-Class; Retreat to Coralhelm; Trumpeting Carnosaur
- Easy (card JSON + scenarios only): Apex Altisaur; Burgeoning; Darkest Hour; Embermouth Sentinel; Stonehewer Giant; Stormbreath Dragon; Terastodon; Teysa, Orzhov Scion; The Ooze; Thrakkus the Butcher; Triumph of the Hordes; Vindictive Vampire; Sakura-Tribe Scout; Semblance Anvil; Skyshroud Ranger; Tatyova, Steward of Tides; Thunderherd Migration; Tribute Mage; Walking Atlas

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S08.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S08","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s08.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s08.md.
2. Branch claude/engine-load-1128-w2-s08 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: draw and discard, cost changes, tutors and searches, untapping; and these mechanics, which no other session in your wave builds: discover, soulbond. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S08.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s08` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S09 · tokens, counters, sacrifice + combat & equipment (26 cards, 41.5 pts)

```text
You are worker session W2-S09 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 26 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Abzan Falconer; Entreat the Angels
- Moderate (small engine change likely): Luminarch Ascension; Mycoloth; Regna, the Redeemer; Birthing Pod; Savage Stomp
- Easy (card JSON + scenarios only): Action News Crew; Bane of Progress; Beorn's Hospitality; Camaraderie; Ulvenwald Hydra; Unsparing Boltcaster; Urza's Ruinous Blast; Vexing Drone; Vorinclex, Voice of Hunger; World Shaper; Zopandrel, Hunger Dominus; Atzocan Seer; Battle Cry Goblin; Breath of Fury; Conjurer's Bauble; Faith's Reward; Pia and Kiran Nalaar; Reshape; Urza's Bauble

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S09.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S09","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s09.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s09.md.
2. Branch claude/engine-load-1128-w2-s09 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: token creation, +1/+1 and other counters, sacrifice outlets, anthems; and these mechanics, which no other session in your wave builds: devour, miracle, outlast. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S09.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s09` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```

### W2-S10 · tokens, counters, sacrifice + combat & equipment (26 cards, 40 pts)

```text
You are worker session W2-S10 of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 26 cards from Rob's handoff (T3+T4), one of 10 parallel sessions in Wave 2. You do not merge, open a PR or run GitHub CI; a single integration session (<MERGE_SESSION_ID>) does that.

YOUR CARDS (do them in this order: higher tier first, complex first):
- Promote (compiler candidates; review first, it is cheap): none
- Complex (new engine rule expected): Gearbane Orangutan; Call the Coppercoats
- Moderate (small engine change likely): Eldritch Evolution; Magma Opus; Ravenous Amulet; Rite of Replication
- Easy (card JSON + scenarios only): Antagonist Incorporator; Batterskull; Bloodforged Battle-Axe; Bruenor Battlehammer; Kaldra Compleat; Maul of the Skyclaves; Pathbreaker Ibex; Raging Swordtooth; Ral's Reinforcements; Selesnya Guildmage; Skirge Familiar; Song of the Worldsoul; Tendershoot Dryad; Urban Evolution; Wirewood Lodge; Wooded Bastion; Knight of the Stampede; Kodama of the East Tree; Otepec Huntmaster; Runic Armasaur

1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things") and CLAUDE.md, then docs/engine/card-load-2026-10-23/BRIEF.md and follow its procedure ("Read first", "The order of work", "Rules", "Done means") with these overrides: your lane file is docs/engine/card-load-2026-11-28/lane-W2-S10.json (create it from the attached file, or from the list above as {"schema":"library-load-lane@1","lane":"W2-S10","cards":[{"name":...}],"review":[{"name":...}]}); skip docs/ACTIVE.md (frozen); your breaks file is game/tools/batch/breaks-1128-w2-s10.py; your waves sheet is docs/engine/waves/2026-11-28-w2-s10.md.
2. Branch claude/engine-load-1128-w2-s10 from origin/main (after Wave 1 is merged; confirm kicker and strive already exist before building them). Engine rules you own: token creation, +1/+1 and other counters, sacrifice outlets, anthems; and these mechanics, which no other session in your wave builds: kicker, strive. A card that needs a rule outside that: stop on it, name the rule, go on.
3. Per card: `node game/tools/interaction-census.mjs --card "<name>"` first; write game/engine/cards/<letter>/<slug>.json + <slug>.scenarios.json per game/tools/batch/README.md; faithful to Oracle text and CR; players decide; minimal engine changes with one break each. Never touch data/live-load.json, data/live-state.json, release/, wrangler config, or another session's cards. Do not hand-edit generated files beyond running the --write regenerations on your branch; the integration regenerates them again.
4. QA: BRIEF.md "Done means" in full, plus `node tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-W2-S10.json` listing only what you stopped on, and `bash tools/local-ci.sh HEAD 0` SCAN PASS.
5. UAT: use the repo's prove-a-change skill to play each Tier-1/Tier-2 card (all cards if time allows) at a real table built with the table's new-match flags, from untapped lands, and confirm every mode, cost and target is offered and resolves as the Oracle text says. Record what you played.
6. Commit, then `git push -u origin claude/engine-load-1128-w2-s10` (no PR). Then send_message to <MERGE_SESSION_ID>, and post the same as a comment on Linear issue <LINEAR_ISSUE>, with the hand-off AGENTS.md requires: branch and head commit; cards loaded / promoted / stopped on (with the missing rule for each); engine files touched (flag cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs); the QA and UAT commands and their results. 30 lines or fewer. If you run long, stop at a clean, passing point and say where.
```
