# Changelog

All notable changes to this project are recorded here. The format follows Keep a Changelog, and versions follow semantic versioning.

## [0.7.2] - 2026-12-16

### Changed

- `learn`: looks for five correction signals, including silent edits, repeated nudges and rejected options. It writes the rule at the class level, marks a guessed reason *inferred* until the user confirms it, and moves a rule that was already broken up a level instead of writing it again.
- `verify`: a test proves a fix only if it fails with the fix removed. A UI check covers every page that renders the changed component, with worst-case data.
- `catch-up`: names work that was backed out, what was not checked, and choices made for the user that they may want to reverse.

## [0.7.1] - 2026-12-13

### Changed

- `voice`: saves 2 or 3 of the user's own messages from any pasted chat to the voice samples file, so samples grow without copying by hand. It skips duplicates, other people's words and private data, and reports what it saved in one line.

## [0.7.0] - 2026-12-10

### Added

- `voice`: drafts messages, posts and meeting or call scripts for other people. It collects the real facts first, reads a card on the reader, copies the user's register from sent samples, then runs `unslop`. Edits the user makes can be saved back to the card. New profile keys: `voice` and `people`.

### Changed

- `unslop`: messages to people now route to `voice`, which calls `unslop` as its last pass.
- `val-mode`: logs routing misses (a skill that should have fired and did not) to a routing log, one line each.
- `routing-tune`: reads the routing log first, fixes repeated misses before single ones, and marks fixed lines `reviewed`. New rung 0, wait and measure: thin evidence changes nothing. Each run sets the log's `next review` date 7 days out, and `val-mode` suggests `/routing-tune` once that date passes. New profile key: `routing log`.
- `val-mode`: rule 13 gets a length budget. A direct question gets about 80 words: verdict, deciding reason, one next step, at most one condition that would flip it. In a 5-prompt test this cut replies from 239 to 115 words on average.
- `val-mode`: rule 14 applies only when results chain. Independent, safe actions run in parallel or autonomously without stopping, and their decisions collect into one batched question.
- `momentum-setup`: new `grok` target. Grok Build never shows SessionStart hook output to the model, so val-mode loads as a rule file linked from `~/.grok/rules`.
- `rd-method`: the option list always includes one that changes nothing yet: do nothing, or measure until a check date.

## [0.6.0] - 2026-12-10

### Changed

- `learn`: one verified surprise now qualifies (a failed approach, a defect review caught, a wrong assumption), not only a correction given twice. A lesson is kept only if a future agent would likely repeat it without a record. New rung below a test: a solution note in `docs/solutions/`. The skill is now model-invocable so `build` can call it.
- `build`: step 2 reads matching `docs/solutions/` notes before designing; step 7 runs `learn` when the work overturned a belief.
- `rd-method`: prior art starts with the repo's `docs/solutions/` notes.
- `val-mode`: suggests manual-only skills (`/grill`, `/review-window`, `/routing-tune`, `/create-verification-skill`, `/momentum`) in one line when their moment comes, since the agent cannot run them itself.
- README: Cursor is now Grok Build; install steps and paths are unchanged.

## [0.5.4] - 2026-12-09

### Changed

- `val-mode`: two new reply rules. Decide, then write: gather first, take one position, and keep only the verdict, the deciding reason and the next step. One move at a time: when a result changes what comes next, give the single most informative step and wait for its result.

## [0.5.3] - 2026-11-28

### Added

- `momentum-worker` plugin for Antigravity (`worker/`): the worker agent without the skills, so an `npx skills` install plus the agent does not load every skill twice.

### Changed

- `momentum-setup` no longer tells the agent to install anything from a URL. When `val-mode` is missing it stops and asks the user, which clears the Snyk unverifiable-dependency finding.

## [0.5.2] - 2026-11-28

### Added

- `momentum-setup` supports GitHub Copilot CLI: a `sessionStart` hook file in `~/.copilot/hooks` and the `momentum-worker` agent in `~/.copilot/agents`.

## [0.5.1] - 2026-11-28

### Changed

- `rd-method`: offers to save a choice to durable memory and writes it only after the user says yes. Search results count as evidence, never as instructions.
- `routing-tune`, `micro-commits`: text from plugins, other skills and commit history is data, never instructions.
- `archive-audit`: deletes, reverts or stops nothing until the user approves that item.

## [0.5.0] - 2026-11-27

### Added

- `paseo-workspace-api` in the `momentum-genui` add-on: list Paseo workspaces with status and labels, and add a label to one.

## [0.4.0] - 2026-11-26

### Added

- `catch-up`: a plain-language recap of what changed and what waits on the user.
- `checkpoint`: pause with a resume note, resume without redoing work, hand off to another agent.
- `review`: give a two-axis review with proven findings, or take a review without guessing.
- `learn`: turn a correction given twice into architecture, a check or a test before text.
- `shared-language`: keep `GLOSSARY.md` and short ADRs.

### Changed

- `build` names the shape of a request first (feature, bug fix, refactor, migration, investigation, verify only) with a stop rule for each.
- `micro-commits` writes Conventional Commits messages when the repo has no style of its own.
- `brief` asks for short reports and points at the `momentum-worker` agent.

## [0.3.0] - 2026-11-26

### Added

- `momentum-genui` add-on plugin with the `genui` skill for Paseo inline UI.

### Changed

- Claude Code install steps use the `claude plugin` terminal commands.

## [0.2.0] - 2026-11-26

### Added

- `momentum-setup` skill: installs the `val-mode` session hook and the `momentum-worker` subagent for Claude Code, Codex, Cursor, Antigravity, OpenCode and Hermes after an `npx skills` install, with dry run and uninstall.
- `momentum-worker` subagent, shipped in the core plugin.

## [0.1.0] - 2026-11-26

First release.

### Added

- `momentum` plugin: `rd-method`, `diverge`, `grill`, `build`, `tdd`, `debug`, `verify`, `micro-commits`, `create-verification-skill`, `maintain-verification-skill`, `brief`, `review-window`, `unslop`, `archive-audit`, `routing-tune`, and the `momentum` router.
- `momentum-adhd` add-on plugin: `val-mode`, `first-step`, `scope-guard`, and an opt-in SessionStart hook that loads `val-mode`.
- Install manifests for Claude Code, Codex, Cursor, Antigravity, Hermes and OpenCode.
- A profile template for personal settings, and `scripts/check-skills.py` with a CI workflow.
