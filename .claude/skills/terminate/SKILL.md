---
name: terminate
description: End-of-session — generate handoff report, suggest commit, and wrap up
user-invocable: true
---

## Session Termination Procedure

The user is ending this session. Generate a handoff report so the next session can pick up instantly.

### Step -1: Write termination sentinel (do this BEFORE ANYTHING ELSE)

Write a sentinel file to signal that termination is in progress:

```
scripts/output/.terminating
```

Contents: one line — `TERMINATING: <timestamp> — <one-line description of what was in flight when terminate was called>`

Example: `TERMINATING: 2026-04-23 18:30 — auth flow half-implemented, middleware wired, tests not yet written`

This file is the crash-recovery signal. If compaction or a context limit interrupts the terminate sequence before it completes, the next session's `/initiate` will find this file and know to complete the terminate rather than resume work. Delete this file as the very last action in Step 5.

### Step 0: Commit check (do this FIRST)

Run `git status` and `git diff --stat`. If there are uncommitted changes:

⚠️ **Stop and tell the user before proceeding.** Uncommitted work forces the next session to spend tokens reconstructing state from diffs instead of reading clean commit history. That exploration costs real money.

Suggest a commit message covering the session's work and ask the user to commit before you continue with the handoff. Only proceed to Step 1 after the user responds (commit, skip, or defer).

### Step 1: Gather state

Run these in parallel:
- `git log --oneline -5` — recent commits
- `git status` — confirm current state after any commit

### Step 2: Write the handoff report

Write a **timestamped** handoff file: `scripts/output/session-handoff-YYYYMMDD-HHMM.md` (e.g. `session-handoff-20260331-1430.md`). Use today's date and current time. Create the directory if needed. Keep it under 80 lines. Include:

**Settled decisions** (names chosen, acronyms selected, options picked): log these explicitly in Key decisions as `[Thing]: chosen value`. These are the facts most likely to be asked about in future sessions and least likely to survive as only a memory.

1. **The Product** — one paragraph: what this app/service does, who it's for
2. **Stack** — one line: framework, language, DB, key APIs/services
3. **Business Context** — one line: who's building it, what stage, what's the goal
4. **Current State** — today's date, current branch, what just got done this session, what's pending/blocked
5. **Stopped Mid-Task** — if the session ended before completing something in progress, say so explicitly: what task, what was left, where to pick it up. This is distinct from Pending (backlog) — it's the thing the user would have done next if cost hadn't forced a stop. If nothing was mid-flight, omit this field entirely.
6. **Key files** — only files the next session will definitely need to touch
7. **Quick verify** — a shell snippet to confirm the app runs and recent work is intact

Do NOT include: full architecture docs, file trees, API specs, or anything already in CLAUDE.md or memory files. The goal is minimal context that gets a fresh session productive in 30 seconds.

### Step 3: Update memory if needed

If anything happened this session that future sessions should know about (feedback, corrections, project decisions), save it to the appropriate memory file. Don't duplicate what's already in memory.

### Step 4: Confirm clean state

If the user committed in Step 0, verify with `git status` that the working tree is clean. If they skipped, note the uncommitted files in the handoff report under a `## ⚠️ Uncommitted work` section so the next session knows to deal with it immediately.

### Step 5: Sign off

Delete the sentinel file and your session state file:

```bash
rm scripts/output/.terminating
rm scripts/active-sessions/session-<your-timestamp>.md 2>/dev/null
```

Output a brief summary:
```
## Session Complete

**Committed:** [yes/no — commit hash if yes]
**Handoff:** scripts/output/session-handoff-YYYYMMDD-HHMM.md
**Key takeaway:** [one sentence — what was accomplished or decided]

Ready to close. Next session: run `/initiate` to pick up where we left off.
```
