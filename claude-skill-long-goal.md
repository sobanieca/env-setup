---
name: long-goal
description: Set up a big goal so Claude Code keeps working on it unattended across usage limits - a GOAL.md file as the memory, and a loop that starts Claude again after the 5-hour or weekly limit resets. Use when asked to work on a large goal without supervision, to keep going after usage limits are reached, or to resume automatically when the limit unlocks.
---

The person wants a big goal done without watching it, through one or more usage-limit resets. A run that hits a limit
fails; the next run after the reset must pick up where the last one stopped. Two things make that work: a **progress
file on disk** (conversation context is lost or compacted, the file is not) and **something that starts Claude again**.

## 1. Write GOAL.md

Ask for the goal if it was not given, read enough of the project to split it, then write `GOAL.md` in the root of the
project:

```markdown
# Goal
<the goal, in the person's words, plus constraints and what is out of scope>

STATUS: IN PROGRESS

## Done when
<a concrete check: tests pass, feature X works end to end, ...>

## Items
- [ ] <small step that fits easily in one run, with how to verify it>
- [ ] ...

## Progress
<one dated line per finished item: what was done, the commit, anything the next run must know>

## Blocked
<actions denied by permissions, decisions only the person can make, questions - each with what was skipped>
```

- Items small: a run cut off by the limit mid-item should lose little.
- Keep GOAL.md (and the loop files below) out of commits without touching `.gitignore`: add them to
  `.git/info/exclude`, unless the person wants them tracked.
- Show the person the items and let them adjust before starting the loop.

## 2. The rules each run follows

Every run, interactive or headless, works the same way:

1. Read GOAL.md - Progress and Blocked first.
2. Take the first unchecked item, implement it, verify it (tests, lint, a run).
3. Commit if the user's and the project's git rules allow it (never push unless they say so), so each item is a
   checkpoint.
4. Tick the item, add a Progress line, write anything skipped to Blocked. Save GOAL.md before starting the next item.
5. When "Done when" holds, set `STATUS: DONE`. When nothing can move on without the person, set `STATUS: BLOCKED`.

## 3. Start the loop

Offer both ways; recommend B for anything that runs overnight or over several limit windows.

**A - `/loop` inside the session.** The person types it in a session running in tmux:

```
/loop Work on GOAL.md following its rules: next unchecked item, verify, commit, update Progress. Stop the loop when STATUS is DONE or BLOCKED.
```

Without an interval Claude paces itself; each wake-up is at most an hour later, so the first one after a limit reset
continues the work. Weak spot: if a run fails before it schedules its next wake-up, the loop can end.

**B - a shell loop around headless `claude -p`** (most reliable: every pass is a fresh run, a run that fails on the limit
is just retried later). Write `goal-loop.sh` next to GOAL.md:

```bash
#!/usr/bin/env bash
cd "$(dirname "$0")"
PROMPT='Continue the goal in GOAL.md. Read Progress and Blocked, do the next unchecked item, verify it, commit if the git rules allow, tick it and add a Progress line. Write any action that was denied or needs the person to Blocked. Set STATUS: DONE when "Done when" holds, STATUS: BLOCKED when nothing can move on without the person.'
until grep -qE '^STATUS: (DONE|BLOCKED)' GOAL.md; do
  echo "=== $(date -Is)" >> goal.log
  if claude -p --permission-mode auto "$PROMPT" >> goal.log 2>&1; then
    sleep 30     # run finished, go on
  else
    sleep 900    # failed, most likely the usage limit: retry every 15 min until it resets
  fi
done
echo "=== $(date -Is) finished: $(grep -E '^STATUS:' GOAL.md)" >> goal.log
```

`chmod +x goal-loop.sh`, exclude `goal-loop.sh` and `goal.log` in `.git/info/exclude`, and start it in a detached tmux
window so it outlives the session and the SSH connection:

```bash
tmux new-window -d -n goal "$PWD/goal-loop.sh"
```

Watch it with `tail -f goal.log`; stop it by closing the window or setting `STATUS: BLOCKED` in GOAL.md.

## Permissions

- Headless runs never ask: whatever the permission mode would ask about is denied and the run goes on. So nothing
  stalls, but a needed step can be skipped - that is why skipped actions go to Blocked.
- `--permission-mode auto` keeps the runs in auto mode whatever `defaultMode` in settings says. Use
  `bypassPermissions` only in a throwaway VM or container.
- Before starting, check that the commands the items need (test runner, build, git) are allowed, or the runs will
  skip them.

## When it is done

Tell the person to look at GOAL.md (Progress, Blocked) and `git log`. Remove `goal-loop.sh` and `goal.log` and,
once they are happy, GOAL.md.
