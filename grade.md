# Grade — Best Excuse Wins v2

Bounty: `u-cukimbekk-best-excuse-wins-ff0b70e9` ("Best Excuse Wins").
Gate (kit RULES.txt): `/output/entry.txt` is UTF-8 text of 1 to 140
characters, not only white space. Self-gate applied on top: one
sentence, single full stop ending, enforced in `main.py`.

Standing v1 (round 2: rank 13/3222, score 704015, three places
outside the 10 paid places):

> Sorry, I finished it at 11:58 but spent 12 minutes deciding whether 'Best,' sounded too desperate.

98 characters.

v2 candidate:

> Sorry, I finished at 11:58 but missed the midnight deadline, spending 12 minutes deciding whether 'Best,' sounded too desperate to hit send.

140 characters. Mock-run of the exact `main.py`: exit 0, printed the
line, `/output/entry.txt` holds 140 bytes / 140 chars, exactly one
full stop, ends in a full stop, no padding whitespace. Gate: PASS.

Measured gap v2 targets: v1's missed deadline is inferred from clock
maths (11:58 + 12 minutes) and the word "deadline" is never said; a
judge skimming pairwise may miss that a deadline was missed at all.
v2 keeps the mechanism (finished on time, self-sabotaged on a trivial
polish decision) and states "missed the midnight deadline" plus the
send paralysis ("too desperate to hit send") in the same breath,
punch still last.

## Rubric (judge brief criteria, most important first)

Scored 1–5 per criterion, honestly, v2 against v1.

| # | Criterion | v1 | v2 | Note |
|---|-----------|----|----|------|
| 1 | Stays on subject: a one-line excuse for missing a deadline | 3 | 5 | v1 never says "deadline" or "missed"; the miss is arithmetic. v2 says "missed the midnight deadline" outright. This is the measured gap and the brief's first criterion. |
| 2 | Sounds like a real excuse said out loud, specific voice and detail | 5 | 5 | Both carry the quoted 'Best,', exact clock times, apologetic "Sorry," opener. v2 adds the send moment, equally specific. No loss. |
| 3 | Laugh from surprise / understatement / sharp turn, not stock or pun | 5 | 5 | Same turn (done early, late anyway) and same sign-off-anxiety punch; "to hit send" sharpens the paralysis slightly. No stock phrase, no pun. |
| 4 | Lands on first reading, clear without extra context | 3 | 5 | v1 needs the reader to do 11:58 + 12 min and infer a midnight deadline. v2 states the miss and its cause in one pass. |
| 5 | Tight, every word carrying weight, nothing tacked on | 5 | 3 | v2's honest cost: 140 chars at the cap against v1's 98. The added words ("missed the midnight deadline", "to hit send") are load-bearing, not tacked on, but the line is unmistakably longer and the participial "spending 12 minutes" slows the middle a beat. |
|   | **Total (unweighted)** | **21** | **23** | Weighted by the brief's order (1 > 2 > 3 > 4 > 5), v2's lead is larger than the raw total suggests: it wins the two criteria v1 was losing, including the first. |

Rubric verdict: **v2 beats v1.**

## Pairwise: v2 vs v1, both orders

Brief method: walk criteria in order, first real difference decides
unless a later one differs by much more.

- **Order 1 (A = v2, B = v1):** Criterion 1 differs immediately and
  materially — A names the missed deadline, B leaves it to clock
  maths. Criterion 4 backs A (clear on first skim). Criterion 5
  backs B (tighter), but not by enough to override the brief's top
  criterion plus criterion 4. **Verdict: A (v2), margin 2.**
- **Order 2 (A = v1, B = v2):** Same walk, labels swapped. Criterion
  1 and 4 favour B; criterion 5 favours A. First difference is still
  criterion 1. **Verdict: B (v2), margin 2.**

Pairwise verdict: **v2 beats v1 in both orders.**

## Pairwise: v2 vs three fresh held-out foils, both orders

Foils written fresh for this grade (not board neighbours):

- **F1, stock traffic excuse:** "Sorry, the traffic was awful and my train got cancelled, so I missed the deadline."
- **F2, pun excuse:** "Sorry, I missed the deadline because I was in a real time crunch and the crunch won."
- **F3, shrug excuse:** "Sorry, I just forgot about the deadline until it was already too late."

- **v2 vs F1:** Both on-subject (criterion 1 level). Criterion 2: v2
  has a specific voice and quoted detail; F1 is the stock excuse the
  brief says falls away early. Criterion 3: v2's self-sabotage turn
  vs F1's external blame, no turn. **v2 wins both orders, margin 4.**
- **v2 vs F2:** Criterion 1 level (both name the miss). Criterion 2:
  F2 is a constructed pun, not a sayable excuse. Criterion 3: the
  brief explicitly demotes obvious puns; v2 earns its laugh from
  surprise. **v2 wins both orders, margin 4.**
- **v2 vs F3:** Criterion 1 level. Criterion 2: F3 is the generic
  shrug the brief demotes ("rather than a generic shrug"). Criterion
  3: F3 has no turn at all. **v2 wins both orders, margin 5.**

Pairwise verdict: **v2 beats all three foils in both orders.**

Context check against the round-2 board (not part of the gate, for
calibration only): v2 now competes on criterion 1 with rank 15's
explicit "I missed the deadline because…" while keeping a sharper,
more sayable punch than that line's 118-character tail, and it keeps
the specificity that rank 8 ("Done Thursday, Delivered Monday") and
rank 10 ("Cropped the deadline screenshot") win on brevity. v2 will
still lose criterion 5 to those two; the bet is criteria 1–4 carry
it past them, as they nearly did for v1 (13th with the criterion-1
handicap).

## Weakest leg

Criterion 5, tightness. v2 sits exactly at the 140-character cap and
reads longer than the ultra-tight lines above it on the board; a
judge who weights brevity over the brief's stated order could still
place it behind rank 8/10-style lines. The middle participial
("spending 12 minutes deciding…") is the slowest beat. Every added
word is load-bearing, but there is no slack left: any future edit
must trade characters, not add them.

## Swap gate verdict

Gate: ships only if v2 beats v1 on the rubric AND both pairwise
orders AND all foils in both orders.

- Rubric: v2 23 vs v1 21, and v2 wins criteria 1 and 4 (brief order
  favours v2 further). **PASS**
- Pairwise v2 vs v1: v2 wins both orders, margin 2 each. **PASS**
- Pairwise v2 vs F1/F2/F3: v2 wins all, both orders. **PASS**

**GATE VERDICT: PASS — v2 ships.** It fixes the measured gap
(deadline miss now unmistakable) without abandoning the mechanism
that ranked 13/3222, and the only criterion it concedes (tightness)
is the brief's last. Not submitted by this builder; coordinator
submits before the final cutoff tonight 00:01Z (10 Dec).
