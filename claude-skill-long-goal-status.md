---
name: long-goal-status
description: Report how a long goal set up with the long-goal skill is going - whether goal-loop.sh is running or waiting for the usage limit, every finished item with its time and commit, the decisions the runs made that the person should review, what was simplified, what was left for later items, and what is Blocked. Use when asked about the progress or status of the goal, the goal loop, GOAL.md, goal.log or the decisions made.
allowed-tools: Read Bash(pgrep:*) Bash(grep:*) Bash(tail:*) Bash(git log:*) Bash(git -C:*) Bash(tmux list-windows:*) Bash(ls:*)
---

Report on a goal of the `long-goal` skill, so the person can catch up without having watched it. The files:
`GOAL.md` (the plan, its Progress and Blocked), `goal.log` (what each headless run said when it ended, a
`=== <time>` line before each), the decisions log named on the `Decisions:` line of GOAL.md (or `DECISIONS.md`, or the
project's ADR folder) and the git history. Read only: change nothing, and start or stop the loop only when asked.

## 1. Find the goal

- `GOAL.md` in the current folder or the root of its git repository.
- Otherwise the running loops: `pgrep -af goal-loop.sh` gives the path of each script; its folder holds the goal.
- More than one goal: report each. None found: say so.

## 2. Read everything since the goal started

- **GOAL.md** whole: STATUS, the items (done `- [x]`, left `- [ ]`, the first left is the current one), Progress,
  Blocked.
- **goal.log** whole (read it in parts when it is long): each run's summary - the item, its commits, what it
  checked, what it simplified, the choices it made, what it left for later items. Runs that only say a usage limit was
  hit ("You've hit your ... limit · resets <time>") are pauses: group them into one span each.
- **The loop**: is the `goal-loop.sh` of that folder running (`pgrep -af goal-loop.sh`), and is a run in progress now -
  the last `===` line with nothing after it, or commits newer than the last summary (`git log --oneline`)?
- **The decisions log**: the entries added since the goal started (`git log` of that file, or the dates of its
  entries), read whole.

## 3. Report

Lead with one or two sentences: how it is going, how many items are done of how many, and what the loop is doing now
(running item X / paused on the usage limit until <time> / stopped / DONE / BLOCKED). Then:

1. **A table of the finished items**: time of the run, the item in a few words, its commits (a simplification commit
   marked as such). Mention the pauses on the usage limit in one sentence, not as rows.
2. **Simplifications** the runs made: what was dropped or merged, one line each.
3. **Decisions to review** - the most useful part, so take care with it: the choices the runs made on their own that
   change behaviour, security, limits, cost, data kept, or what the person must do to deploy or operate. Each in one
   or two plain sentences: what was decided and what it means for users or for the person. Leave out mechanical
   choices nobody would argue with. Point at the decisions log for the rest.
4. **Left for later**: work a run deferred to a later item, and gaps known for now (an endpoint answering 501, a limit
   not counted yet), with the item that will close each.
5. **Blocked**: every entry, with what the person must do. Say "nothing blocked" when it is empty; mention entries that
   were blocked and are resolved only if it matters.
6. **Anything wrong**: the loop stopped while STATUS is IN PROGRESS, the same item failing in several runs, a run that
   errored for another reason than the usage limit, work left uncommitted. Say how to restart a stopped loop:
   `tmux new-window -d -n goal "<folder>/goal-loop.sh"`.

End with the path of `goal.log` for the full text.
