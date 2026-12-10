---
name: learn
description: Turn a lesson into structure so the next agent does not repeat the mistake. Use for "learn from this", "you keep doing X", "stop making this mistake", after the user corrects the same thing twice, when verified work overturned a belief (a failed approach, a defect review caught, a wrong assumption), or at the end of a session. Not for work that went as planned.
---

# Learn

A lesson comes from a correction given twice, or from one verified surprise: an approach that failed, a defect review caught, an assumption or doc that was wrong. Either way the repo is missing something that would have prevented it. More text in a rules file is the weakest fix, because nothing fails when an agent skips it.

Routing misses (the wrong skill fired, a skill never fired) go to `routing-tune`. Everything else comes here.

## Find what to fix

1. **Collect the evidence.** This session's corrections, plus recent commits, reverts, review comments and workaround comments in the repo.
2. **Group mistakes into classes.** A class counts once it has happened twice, or once for a verified surprise.
3. **Keep a lesson only if** a future agent working from the current code, tests and docs would likely repeat the mistake or redo the investigation without it. Effort spent and diff size do not count. Handle one lesson at a time.

## Fix each class at the strongest level that works

1. **Architecture**: give each piece of state one owner and each task one supported way, so the wrong way to do it does not exist.
2. **Types or a lint**: the bad version does not compile, or a check fails with a message that names the right way.
3. **A test** that fails when the behavior breaks.
4. **A solution note** in `docs/solutions/<area>-<slug>.md`, for reasoning no check can carry: measured facts, rejected approaches and why. Write the problem, the wrong belief, the fix, what enforces it (if anything), and the date. Update a note that became wrong instead of adding a second one. `build` and `rd-method` read these before planning.
5. **Text last**: a skill edit or a rule line, only for judgment calls that no check or note can carry.

For each fix, show a check fails on a real past mistake before you rely on it.

## Ask before changing anything

Present three lists: **accepted** (problem, proposed change, where it goes), **rejected** (with the reason), and **later**. Wait for approval before editing any skill, rule or config. Never edit an installed plugin's cache. Propose a change to its source repository instead.

## Keep the record

Add each accepted lesson to a table in the project's agent instructions file: the rule, and what enforces it. When a rule exists but nothing enforces it, that is the next fix.

Done when each accepted lesson is enforced at the strongest workable level and listed in the table, or waiting on the user's approval.
