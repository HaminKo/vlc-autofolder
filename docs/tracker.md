# Tracker: this project's rules for issues

The to-dos are GitHub issues on a Projects board (title and number: the Tracker line in CLAUDE.md; address: docs/local.md). How the board, the statuses, the script and the closing lines work, for every project: `~/.agents/skills/build-issue/github-tracker.md`. Here is only what this project adds. Why it moved here: docs/decisions.md, 2026-12-23.

## Public
- The repo is public: everyone can read issues, comments and attached files. Only the board is private. No personal paths, GitHub login, real names, or logs and screenshots that show them.
- Issues from other people take numbers too and may not be on the board: `tracker.py check` lists the missing ones.

## Numbers
- #N = To do N, also for everything finished before 2026-12-23. Numbers are permanent; gaps are normal.
- The full text of To dos 1 to 6 and 8 is docs/archive/NN-name.md; their closed issues only point there.
- docs/archive/07-window-order-race.md is the copy of To do 7 from the move; issue #7 is the current text. "docs/todo/NN-name.md" in older text is now docs/archive/NN-name.md.

## Order
- **Todo:** what bugs the user or what they want soon, in the user's order, at most 5 (a 6th: ask which one drops back to Backlog). The next build is the first card there.
- **Backlog:** everything else, unordered.

## Labels
- `on-hold`: waits for a condition the body names. `research-first`: needs research before a plan. `someday`: only if the user asks; don't propose it. `steps`: has step sub-issues. No area labels.

## Writing an issue
The sections of .github/ISSUE_TEMPLATE/todo.md, so that a one-line message can start the build:
- Title: the goal in the user's words. Size, Model and Status are board fields.
- Problem / Goal: what is wrong or wanted, with an example. For a bug or research issue, also what the user has seen (it exists, where, what works) and what is already ruled out. Quote the user.
- Another repo's issue numbers go in code marks (`#35`), or GitHub links them to ours.
