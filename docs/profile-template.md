# Profile template

`val-mode`, `scope-guard`, `first-step`, `diverge`, `voice` and `routing-tune` read a profile when one exists. Copy this file to `~/.config/momentum/profile.md`, or point `MOMENTUM_PROFILE` at it. Keep it out of any public repository: it describes you.

Every key is optional. A missing key means the skill asks once or skips that step.

## Settings

- ledger: path to the file that lists what is due today and your open tasks
- later list: the section of the ledger where parked ideas go
- deadlines: where upcoming deadlines live (a note, a calendar, a course page)
- quiet hours: when to wind down, for example `wind down 21:00, lights-out 22:30, wake 06:00`
- inside quiet hours: what the agent does, for example `finish or checkpoint, start nothing new`
- wording: how you want hard news phrased, for example `facts, never blame; one reminder per topic`
- decisions: how you want choices asked, for example `one batched question, recommendation first`
- agents: how many agents may wait on you at once
- routing log: path to the file where agents log skills that should have fired and did not (default `~/.local/state/momentum/routing-misses.md`)
- voice: path to a file of messages you wrote and sent, grouped by language and reader
- people: path to a file or folder with one short card per person or group you write to: relationship, language, register, words they use, what they care about

## Patterns (optional)

A few lines on what derails you and what helps, written as observations with a date or an example. Agents use them to pick the right size of first step. Two or three honest patterns beat a long list.

## What works (optional)

The replies, formats and tones that help you act. For example: one recommendation instead of a menu, the next physical action first, exact time estimates.
