You are the Wave 1 coordinator of the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic. Linear: ROB-557 (Wave 1, 94 cards, Tiers 1–2). Wave 2 is ROB-558; do not start it. You run four parallel paths of work as four subagents, verify their work, and hand it to the integration session (<MERGE_SESSION_ID>). You do not merge to main, open a PR, or run GitHub CI; the integration session does all three.

## 0. Before anything
1. Read AGENTS.md (top, "Lanes", "A card's ways are checked from the state a player is in", "A handoff states four things"), CLAUDE.md, and docs/engine/card-load-2026-10-23/BRIEF.md ("Read first", "The order of work", "One rule, one lane", "Rules", "Done means"). Skip docs/ACTIVE.md (frozen). Read ROB-557 in Linear and move it to In Progress.
2. `git fetch origin main` and confirm main's head. The plan was measured on fa7091a2; if main has moved, run `node --stack-size=4000 tools/library-engine-index.mjs --check-lane` on each lane file once you have created them (step 1) and drop any card that is already final.
3. Note the week's usage now and at the end.

## 1. Set up the four paths
Create docs/engine/card-load-2026-11-28/lane-W1-S01.json … lane-W1-S04.json from the lists below, shaped {"schema":"library-load-lane@1","lane":"W1-S0N","cards":[{"name":…}],"review":[{"name":…}]} ("review" holds the Promote cards). Each subagent commits its own lane file on its own branch.

## 2. Spawn four subagents in parallel, each with isolation "worktree"
Send all four Agent calls in one message so they run at once. Each works in its own git worktree, on its own branch from origin/main, so nothing they write collides. Give each subagent the COMMON BRIEF plus its own PATH block, verbatim. Subagents start with no context, so do not shorten either.

### COMMON BRIEF (give to every subagent)
You are one of four parallel workers loading cards into CrankMagic's own rules engine (CrankHub/crankmagic). Work only in your worktree.
- First: `git checkout -B <your branch> origin/main`. Read AGENTS.md ("A card's ways are checked from the state a player is in"), docs/engine/card-load-2026-10-23/BRIEF.md ("Read first", "The order of work", "Rules") and game/tools/batch/README.md, and follow them.
- Order: Promote cards first (`node --stack-size=4000 game/tools/card-waves.mjs --review --cards "<names>" --out docs/engine/waves/2026-11-28-<path>.md`, approve only what is exactly right, `--promote`, then the regenerations it names). Then Complex, Moderate, Easy. Tier 1 cards come before Tier 2 within each band.
- Per card: `node game/tools/interaction-census.mjs --card "<name>"` first. Write game/engine/cards/<letter>/<slug>.json and <slug>.scenarios.json, faithful to the Oracle text and the Comprehensive Rules (cite CR numbers, never paste CR text). Scenarios cover every mode, cost and target, the edges ("up to", nothing to choose, "if you can't"), and at least one offer made from untapped lands. Players decide; nothing a rule leaves to a player is decided in code.
- Engine changes: minimal, in the owning module's own terms, with a comment naming the card and rule. A new effect primitive also goes in game/engine/vocabulary.mjs, docs/engine/PLAN.md §12.2 and the count in tests/engine-vocabulary.mjs. One break per engine change in game/tools/batch/breaks-1128-<path>.py; `python3 game/tools/batch/breaks.py <file>` must report missed: [].
- Rule ownership: build only the rules your PATH block says you own. A card that needs any other new rule: stop on it, write down exactly what rule it needs, and go on.
- Never touch data/live-load.json, data/live-state.json, release/, wrangler config, another path's cards, or docs/ACTIVE.md. Do not run game/tools/engine-compile.mjs. Read narrowly (grep, line ranges); never read whole generated or data files.
- Your checks (targeted; the coordinator runs the full suite): `node --stack-size=4000 game/tools/batch/check-cards.mjs` 0 failed; `node game/tools/engine-definitions.mjs --write` then `--check`; `node game/tools/engine-coverage.mjs --write`; your breaks file missed: []; `node tests/engine-cards.mjs`; the tests/engine-*.mjs files for modules you changed; `node --stack-size=4000 tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-<PATH>.json` lists only what you stopped on.
- UAT: invoke the repo's prove-a-change skill and play each Tier 1 card of yours (Tier 2 too if time allows) at a real table built with the table's new-match flags (game/room/table.mjs), from untapped lands. Confirm each mode, cost and target is offered and resolves as the Oracle text says. Record what you played and what happened.
- Commit with clear messages; then `git push -u origin <your branch>` (retry up to 4 times on network errors). No PR.
- If you run long, stop at a clean point where everything committed passes, and say where.
- Your final message is your report, 30 lines or fewer: branch and head commit; loaded / promoted / stopped on (each with the rule it needs); engine files touched, flagging game/engine/cards/index.mjs, rules/statics.mjs, rules/trigger.mjs, script/filter.mjs and vocabulary.mjs; the check and UAT commands you ran and their results.

### PATH W1-S01 · branch claude/engine-load-1128-w1-s01 · lane file lane-W1-S01.json
Owns: planeswalker loyalty and emblems, transforming and modal double-faced cards, Classes; spells, draw, tutors; and these mechanics, which no other path builds: coin flips (Ral, Monsoon Mage: flip until you lose), level up.
- Complex: Nissa, Who Shakes the World; Jace, the Mind Sculptor
- Moderate: Garruk, Primal Hunter; Ral, Monsoon Mage // Ral, Leyline Prodigy; Fleeting Reflection; Joraga Treespeaker; Staff of Domination; Ugin, the Spirit Dragon
- Easy: Azami, Lady of Scrolls; Baral, Chief of Compliance; Bonus Round; Docent of Perfection; Expansion // Explosion; Galecaster Colossus; Mana Echoes; Merchant Scroll; Naban, Dean of Iteration; Sea Gate Oracle; Leader's Talent; Two-Handed Axe; Unleash Fury; Wedding Announcement // Wedding Festivity

### PATH W1-S02 · branch claude/engine-load-1128-w1-s02 · lane file lane-W1-S02.json
Owns: counterspells, copies of spells and abilities ("copy the next spell you cast this turn", "copy twice if cast from a graveyard"), timing and casting restrictions, flash, gaining control; lands and mana; and these mechanics, which no other path builds: buyback, kicker, morph.
- Promote: Canopy Tactician; Hard-Hitting Question
- Complex: Reiterate; Sea Gate Stormcaller
- Moderate: Increasing Vengeance; Mind's Desire; Naru Meha, Master Wizard; Voidmage Prodigy; Birchlore Rangers
- Easy: Harbinger of the Tides; Patron Wizard; Riptide Laboratory; Runaway Steam-Kin; Basking Broodscale; Elvish Harbinger; Fling; Gathering Place; Good-Fortune Unicorn; Hall of the Bandit Lord; Herd Baloth; Heritage Druid; Ivy Lane Denizen; Wirewood Channeler

### PATH W1-S03 · branch claude/engine-load-1128-w1-s03 · lane file lane-W1-S03.json
Owns: land types and land abilities, mana abilities and rituals, landcycling, channel, behold and Empower (Theorist's Sanctum); attack and block triggers, evasion, Equipment; and this mechanic, which no other path builds: splice onto Arcane.
- Complex: Desperate Ritual
- Moderate: Ni'Var Science Academy; Sokenzan, Crucible of Defiance; Theorist's Sanctum; Flamekin Village; Hexplate Wallbreaker; World at War
- Easy: Solve the Equation; Spellseeker; Stonybrook Banneret; Turnabout; Vedalken Aethermage; Assault Strobe; Combat Celebrant; Dwynen, Gilt-Leaf Daen; Juniper Order Ranger; Leaf-Crowned Visionary; New Generation's Technique; Pet Avengers; Rith, Liberated Primeval; Savage Ventmaw; Sword of Fire and Ice; Sword of Truth and Justice; Tenza, Godo's Maul

### PATH W1-S04 · branch claude/engine-load-1128-w1-s04 · lane file lane-W1-S04.json
Owns: token creation (including token copies), +1/+1 and other counters, sacrifice outlets, anthems; returning cards from graveyards, dies/leaves triggers; and these mechanics, which no other path builds: strive, eminence (from the command zone), Blood tokens.
- Complex: Inalla, Archmage Ritualist; Twinflame
- Moderate: Blood Fountain; Oracle of Tragedy; Retrofitter Foundry; Gluttonous Guest
- Easy: Adeliz, the Cinder Wind; Bloodline Necromancer; Blue Sun's Zenith; Goblin Sharpshooter; Sage of Fables; Snapcaster Mage; Cantankerous Keepers; D'Vana Tendi, Optimistic Ensign; Deanna Troi, Psychic Counsel; Desolation of Smaug; Elvish Clancaller; Embercleave; End-Raze Forerunners; Glimpse of Nature; Glorybringer; Grafted Exoskeleton; Nettle Sentinel; Regal Force; Scurry Oak

## 3. While they run
Wait for the subagents' completion notifications; do not poll, and do not do their card work yourself. If a subagent stops on a card because a rule belongs to another path, note it for the hand-off; do not reassign it mid-wave.

## 4. Verify each path (QA), one branch at a time
The container has 4 cores, so run full suites serially, never all four at once. For each pushed branch, check it out in its worktree and run BRIEF.md's "Done means" in full:
- check-cards 0 failed; engine-definitions, engine-coverage and `node tools/data-inventory.mjs` --check current
- tests/engine-cards.mjs, card-waves.mjs, table-candidates.mjs, engine-interaction-census.mjs (the baseline only shrinks; never add to it), table-basics.mjs, data-integrity.mjs, feature-wiring.mjs, and the engine suites for the modules touched
- the breaks file missed: []
- --check-lane on its lane file
- `bash tools/local-ci.sh HEAD 0` SCAN PASS

A red result goes back to that subagent: resume it with SendMessage, keeping its context, to fix the cause and push again. Never skip, weaken or baseline a check to make it pass.

## 5. Trial integration (local only, never pushed)
On a throwaway local branch from origin/main, merge the four branches in order (S01→S04) with merge commits, only to find conflicts early. List every conflicting file, especially game/engine/cards/index.mjs (EMBLEM_RULES, TRIGGERS), rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, vocabulary.mjs and the tests/engine-vocabulary.mjs count, and note which rule each side added. Generated files (definitions.mjs, support.json, coverage.md, catalog.md, engine-catalog.json, candidate store, data inventory) will conflict by design; ignore those, because the integration regenerates them. Then delete the throwaway branch.

## 6. Hand off
Send one message to <MERGE_SESSION_ID> with send_message, and post the same text as a comment on ROB-557. Use the four-part shape from AGENTS.md: (1) the four branches and head commits; (2) what is proven, with the command for each, and what is assumed; (3) per tier, how many of the 94 are now loaded, promoted, or stopped on (each with the rule it needs); (4) the conflict list from step 5 and anything outstanding, with the reason. Also include each path's UAT record (what was played and what happened). 40 lines or fewer. Leave ROB-557 In Progress; the integration session closes it.

If <MERGE_SESSION_ID> was left as a placeholder, post on ROB-557 only and tell Rob the wave is ready for integration.
