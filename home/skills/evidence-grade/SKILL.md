---
name: evidence-grade
description: Grade a study, replay, backtest or watch result instead of calling it pass/fail. Use whenever the desk or an agent reports a finding, writes a verdict line ("nothing to build", "no edge", "works"), or when the user says "less black and white", "is that not progress", "how sure are we".
---

# evidence-grade

## Verdict line (every finding)
`<direction> · <grade> · <n> · next rung: <action>`
- **Direction**: what the data points to now, in the user's own score (for a loss-first desk: rug $ and drawdown first, P&L second). Say "helps", "hurts" or "flat"; never "nothing" when it moved the right way.
- **Grade**: one of the five below.
- **n**: the events that carry the claim (lots, rugs, days), not the rows scanned.
- **Next rung**: the cheapest step that would move the grade up one level.

## Grades
1. **Hint**: right direction, n < 20 or one period only. Treat as current best guess; next rung is paper or a watch row.
2. **Lean**: right direction in two independent cuts (time halves, chains, lanes) or n >= 20; not yet beats a matched null. Next rung: smallest live size the project allows for tests.
3. **Likely**: beats a matched null (same lots, random skip of equal rate) and holds out of sample. Next rung: normal size behind a watch.
4. **Shown**: Likely plus a live run at size with the same sign.
5. **Against**: wrong direction in two cuts, or a Likely-grade test in the wrong direction. Only this grade means "drop it".

## Rules
- A positive Hint or Lean is progress: say so, then state its grade. "Not proven" never collapses to "no".
- Split every gain into **fewer trades** vs **better per trade**; report both. A gain that is only fewer trades is checked against a matched null that skips the same share at random.
- Name the main reason it could be luck, and the one test that would rule it out.
- A conflicting larger sample lowers the grade one step; it does not erase the finding.
- Each grade maps to a stake: Hint = paper, Lean = test size, Likely = normal size behind a watch, Shown = normal size. The rung is the default proposal, never a silent build (the user still says yes).
- Write the grade beside the finding in the report and the backlog line; regrade when new data lands, never re-argue the old verdict.
- Watch rows carry the regrade condition: the n or date at which the grade is re-read.
