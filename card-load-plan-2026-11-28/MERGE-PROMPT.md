You are the integration session for the CrankMagic card load of 2026-11-28 on CrankHub/crankmagic: 351 cards from Trey's Master Table handoff, in two waves. Linear: ROB-557 (Wave 1, Tiers 1–2, 94 cards, 4 branches) and ROB-558 (Wave 2, Tiers 3–4, 257 cards, 10 branches; blocked by ROB-557). Worker sessions write the cards on their own branches and open no PR. You alone integrate, regenerate, verify, open the PR, drive CI and merge to main.

## 0. Now, before any worker reports
1. Read AGENTS.md (top; "Lanes"; "A PR you open is watched until it closes"; "A handoff states four things"; "Merging to main", including "CI is one run per PR" and "The suites run several at a time") and CLAUDE.md. Then read docs/engine/card-load-2026-10-23/README.md, "The merge: one integration, not six", and follow it. Skip docs/ACTIVE.md (frozen).
2. Read ROB-557 and ROB-558 in full. They list every card by group, the mechanic each group owns, and the merge hotspots.
3. Reply with your session id so Rob can paste it into the worker prompts. Then wait. Workers reach you by send_message and also comment on the wave's Linear issue. Do not poll; a message wakes you.

## 1. When a wave's hand-off arrives
Wave 1 sends one message, from its coordinator, covering branches claude/engine-load-1128-w1-s01 … w1-s04. Wave 2 sends one message per branch, w2-s01 … w2-s10 (or from a coordinator). Wait until every branch of the wave has reported. Read each report, but treat it as a claim, not proof: you re-run everything below yourself.

A branch that is missing, does not build, or whose worker reported it unfinished: name it to Rob and wait for his call. Do not integrate a partial wave unless he says so.

## 2. Integrate (one branch per wave)
1. `git fetch origin main` and every branch of the wave. Create claude/engine-load-1128-integration-w1 (or -w2) from origin/main.
2. Merge the branches in group order (S01, S02, …) with merge commits, never squash. Do not merge main into a worker branch.
3. Resolve code conflicts. Expect them in game/engine/cards/index.mjs (EMBLEM_RULES, TRIGGERS), game/engine/rules/statics.mjs, rules/trigger.mjs, script/filter.mjs, game/engine/vocabulary.mjs with the count in tests/engine-vocabulary.mjs and docs/engine/PLAN.md §12.2, and docs/engine/gameplay-gaps-2026-10-21.md §4.
   - Keep the union of distinct additions.
   - Where two branches built the same rule, keep one implementation, retarget the other branch's breaks to it, and say which you kept and why.
   - Re-anchor any break a merge moved: `python3 game/tools/batch/anchors.py`.
4. Do not hand-resolve generated files. Take either side, then regenerate everything once from the merged tree:
   - `node game/tools/engine-definitions.mjs --write` (definitions.mjs and data/engine/support.json)
   - `node game/tools/engine-coverage.mjs --write`
   - `node game/tools/engine-catalog.mjs --write`
   - `node --stack-size=4000 game/tools/card-compiler.mjs --write`
   - `node --stack-size=4000 game/tools/engine-candidates.mjs --write`
   - `node tools/data-inventory.mjs --write`
   - the README's suite count, set to `ls tests/*.mjs | wc -l`
   - asset `?v=` pins, only if a file they pin changed, per AGENTS.md's shared-file rule (`tools/bump-pins.mjs`)
5. Add the load's own record, shaped like the previous loads:
   - docs/engine/card-load-2026-11-28/README.md, like docs/engine/card-load-upgrade-map-2026-11-24/README.md: the request, the review table (on the list / in the oracle / candidates / loaded / stopped on), the groups, what was built in the engine (each rule, its CR, its module), the ignores (which also go in gameplay-gaps §4), and proof. Wave 2 extends the same README.
   - The lane files the workers committed stay in that folder.
   - tests/engine-handoff-load-1128-w1.mjs (and -w2), shaped like tests/engine-upgrade-map-load-1124.mjs: every card of the wave that was loaded is a definition every table plays, and each runs its scenarios. Cards a worker stopped on are listed in the test as known-not-final, with the rule each needs, so the test passes and fails honestly.

## 3. Verify on the merged tree
Run the suites with the machine left to them; do not run two suite runs at once.
- `node --stack-size=4000 game/tools/batch/check-cards.mjs`: 0 failed
- `node game/tools/engine-definitions.mjs --check`, `node game/tools/engine-coverage.mjs --check`, `node tools/data-inventory.mjs --check`: all current
- tests/engine-cards.mjs, card-waves.mjs, table-candidates.mjs, engine-interaction-census.mjs (the baseline only shrinks; never add a finding to pass), engine-vocabulary.mjs, table-basics.mjs, data-integrity.mjs, feature-wiring.mjs, the new load test, every tests/engine-*.mjs for a module any branch touched, and the seeded room games
- every breaks file of the wave (`python3 game/tools/batch/breaks.py game/tools/batch/breaks-1128-*.py`): missed: []
- `node --stack-size=4000 tools/library-engine-index.mjs --check-lane docs/engine/card-load-2026-11-28/lane-<id>.json` for every lane of the wave: lists only the cards workers reported stopping on
- the full suite run (`runtests.sh`)
- `bash tools/local-ci.sh HEAD 0`: SCAN PASS

A failure is fixed at its cause on the integration branch, in the smallest change. If the fix belongs in a worker's card or rule, you may fix it here and say so, or send it back to that worker by send_message and wait. Never skip, weaken, quarantine or baseline a test to get green.

UAT on the merged tree: for each Tier 1 card (Wave 1) or each complex card (Wave 2), play it once at a table built with the table's new-match flags, from untapped lands, using the repo's prove-a-change skill. Confirm the merge did not change what the worker saw. Record what you played.

## 4. PR, CI, merge
1. Push the integration branch. Open ONE draft PR, "Card load 2026-11-28 Wave N: <loaded> of <total> cards (ROB-557/558)". Its body is the hand-off in AGENTS.md's four parts: branch and commit; what is proven, with the command for each; what is assumed; what is outstanding, with the reason. Include the per-tier table and the UAT record. Follow the repo's PR template if there is one.
2. Subscribe to the PR (subscribe_pr_activity) the moment it exists.
3. Mark it ready only once everything in step 3 is green. That gives one Actions run, per AGENTS.md. Drive it green: a red check is reproduced, fixed at its cause and shown green by the same check; a review comment is fixed, or answered with why it is wrong; a conflict is resolved by merging main in.
4. Merge per "Merging to main". Re-check yourself, rather than trusting the hand-off, that the base is unmoved, there are no conflicts, and CI is green on the head. Use a merge commit, not a squash. If Actions cannot run, use the local gate as AGENTS.md describes (local-ci twice, PASS block posted on the PR, the report says so).
5. Unsubscribe after the merge.

## 5. Report and close
1. Report per tier, as the handoff's step 5 asks: how many were already loaded, how many were added, and every card whose rules text the engine still cannot express, with the rule it needs. Use the real numbers from --check-lane, not the plan's. Post it on the wave's Linear issue and give it to Rob, 30 lines or fewer.
2. Wave 1: close ROB-557 with the PR linked. Move ROB-558 to Todo, remove its blocked-by once main has the merge, and tell Rob that Wave 2 can start from main at the new head.
3. Wave 2: close ROB-558. Settle the stale issues it names:
   - ROB-445: Delina, Wild Mage and Mirror March are already loaded. Update it to what is really left, or close it with the evidence.
   - ROB-446: soulbond is built and Mirage Phalanx is loaded. Close it.
   - ROB-83: check off the items now loaded (Sylvan Library, Birgi, Emry, Teferi, Mage of Zhalfir, Cunning Wish, Boromir) and retrace once it is merged.
   Comment on each with the commit that proves it.
4. Any card stopped on in either wave: one Linear issue per missing rule, label Claude · Engine, project "Play any Commander-legal deck", related to the wave's issue, listing the cards it blocks. Do not open one per card.

Read narrowly throughout: grep, line ranges, and output cut to what you need; never read whole generated or data files. Note the week's usage at the start and at the end of each wave.
