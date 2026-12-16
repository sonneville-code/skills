---
name: learn
description: Turn a lesson into structure so the next agent does not repeat the mistake. Use for "learn from this", "you keep doing X", "stop making this mistake", after the user corrects the same thing twice, when verified work overturned a belief (a failed approach, a defect review caught, a wrong assumption), or at the end of a session. Not for work that went as planned.
---

# Learn

A lesson comes from a correction given twice, or from one verified surprise: an approach that failed, a defect review caught, an assumption or doc that was wrong. Either way the repo is missing something that would have prevented it. More text in a rules file is the weakest fix, because nothing fails when an agent skips it.

Routing misses (the wrong skill fired, a skill never fired) go to `routing-tune`. Everything else comes here.

## Find what to fix

1. **Collect the evidence.** This session's corrections, plus recent commits, reverts, review comments and workaround comments in the repo. Most corrections are never stated, so look for five signals and keep the user's words or the diff for each:
   - an explicit correction: "no, a shadow, not a border"
   - a silent edit: the user changed a value in a file you wrote. Their value is the rule.
   - a repeated nudge: "smaller", "still too big", "ok". Record where they landed, not the steps.
   - a revert or a rejected option. It says what not to do, and the reason is usually missing.
   - a confirmed choice that a fresh agent would not make on its own
2. **Group mistakes into classes.** A class counts once it has happened twice, or once for a verified surprise. A user who changes their mind about an idea they asked for is exploring. That is not a mistake class.
3. **Keep a lesson only if** a future agent working from the current code, tests and docs would likely repeat the mistake or redo the investigation without it. Effort spent and diff size do not count. Handle one lesson at a time.
4. **Pick the level.** A rule about one instance protects one file. "Never X" breaks the cases where X is right. Write the class: the kind of thing, the value or token from this repo, and "always" or "never". The same correction on two different things is evidence for the class level.
5. **Record the reason.** Use the user's reason in their words. If they gave none, write your best guess, mark it *inferred*, and confirm it before writing it down. The next agent will apply a wrong reason to cases it does not fit.

## Fix each class at the strongest level that works

1. **Architecture**: give each piece of state one owner and each task one supported way, so the wrong way to do it does not exist.
2. **Types or a lint**: the bad version does not compile, or a check fails with a message that names the right way.
3. **A test** that fails when the behavior breaks.
4. **A solution note** in `docs/solutions/<area>-<slug>.md`, for reasoning no check can carry: measured facts, rejected approaches and why. Write the problem, the wrong belief, the fix, what enforces it (if anything), and the date. Update a note that became wrong instead of adding a second one. `build` and `rd-method` read these before planning.
5. **Text last**: a skill edit or a rule line, only for judgment calls that no check or note can carry. Design taste goes in `DESIGN.md` when the project keeps one.

When a rule for this already exists and was broken anyway, move the fix up a level. Writing the same rule a second time changes nothing.

For each fix, show a check fails on a real past mistake before you rely on it. For a text rule, read only the rule and its reason, then picture the original task. If an agent could still get it wrong, add the value, the token or the exception.

## Ask before changing anything

Present three lists: **accepted** (problem, proposed change, where it goes), **rejected** (with the reason), and **later**. Wait for approval before editing any skill, rule or config. Never edit an installed plugin's cache. Propose a change to its source repository instead.

## Keep the record

Add each accepted lesson to a table in the project's agent instructions file: the rule, what enforces it, and the date with the user's words that led to it. When a later correction conflicts, the date shows which rule is newer. When a rule exists but nothing enforces it, that is the next fix.

Done when each accepted lesson is enforced at the strongest workable level and listed in the table, or waiting on the user's approval.
