# Rules wave RW (2026-12-04): the rules the 2026-11-28 card load stopped on

Linear: ROB-614 (parent), with ROB-583..613 as sub-issues. Engine: CrankHub/crankmagic main `ade3379c`.

| Lane | Theme | Rules | Cards | Batch |
|---|---|---|---:|---|
| RW-1 | triggers & combat | ROB-583, 590, 591, 595, 596, 603, 610, 613 | 7 | A |
| RW-2 | costs, timing & activation | ROB-593, 600, 601, 607, 608, 611 | 6 | A |
| RW-4 | replacements, statics & layers | ROB-586, 587, 589, 602, 605, 606 | 5 | A |
| RW-3 | choices & division | ROB-584, 588, 594, 598, 599 | 7 | B (after A merges) |
| RW-5 | mana, zones & hidden information | ROB-604, 609, 612 | 3 | B |
| RW-6 | Necromancy (solo) | ROB-597 | 1 | B (needs RW-4) |
| — | Karn Liberated | ROB-592 | 1 | left stopped (Rob, 2026-12-04) |

Each `lane-RW-N.json` is a `library-load-lane@1` file (the same as Wave 2's) with `owns` (the engine files the lane owns) and, per card, `rules` (its Linear issues) and `stoppedIn` (the Wave 2 path that stopped on it). A lane's branch, `claude/engine-rules-rw-N`, copies its file to `docs/engine/rules-wave-rw/lane-RW-N.json` as its first commit.

Lane names are RW-n, not Rn: Wave 1 already had rules paths R1 and R3 (suite `engine-load-1128-r1`).
