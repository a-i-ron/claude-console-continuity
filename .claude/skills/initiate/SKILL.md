---
name: initiate
description: Session startup — read handoff, check git state, orient on what's next
user-invocable: true
---

## Session Initiation Procedure

You are starting a new session. Run through these steps IN ORDER to get fully oriented, then present a concise briefing to the user.

### Step 0: Check for interrupted terminate

Before anything else, check for the termination sentinel:

```bash
cat scripts/output/.terminating 2>/dev/null
```

If the file exists: a previous session was interrupted mid-terminate (by compaction, context limit, or crash). **Do not read the handoff or present a briefing.** Instead:

1. Tell the user: "Previous session was interrupted mid-terminate. Completing it now."
2. Show the sentinel contents (what was in flight)
3. Run the full `/terminate` procedure from Step 0 — it will write the handoff, update memory, and clean up. The sentinel file will be deleted when terminate completes successfully.

If the file does not exist, proceed normally to Step 0.5.

### Step 0.5: Session state — write yours, read others

**Write your own session state file** so other instances know you're active:

```bash
echo "instance: session-$(date +%Y%m%d-%H%M)
started: $(date '+%Y-%m-%d %H:%M')
repo: $(basename $(pwd))
working-on: initiating
files-active: (none yet)
last-action: $(date '+%Y-%m-%d %H:%M')" > scripts/active-sessions/session-$(date +%Y%m%d-%H%M).md
```

**Read all other session state files** (not your own — read ones written before ~30 seconds ago):

```bash
ls scripts/active-sessions/session-*.md 2>/dev/null
```

If other session files exist, read each one. Surface them in the briefing under "Other Active Sessions". Check for file conflicts: if another session lists a `files-active` entry that you are also about to work on, flag it explicitly.

**JSONL drill-down (optional, on demand):** If you need deeper context on what another instance was doing, extract their recent human turns:

```bash
# Find this project's Claude session directory.
# It lives at: ~/.claude/projects/<encoded-path>/
# The encoded path is your working directory with / replaced by - (and drive letter on Windows).
# Example: /home/alice/my-project  →  home-alice-my-project
# Example: C:\Users\alice\my-project  →  C--Users-alice-my-project
#
# List recent JSONL files (second-most-recent = likely the other instance):
ls -t ~/.claude/projects/<your-encoded-project-path>/*.jsonl 2>/dev/null | head -5

# Extract last 10 human turns from a specific file:
python3 -c "
import sys, json
lines = open(sys.argv[1], encoding='utf-8', errors='replace').readlines()[-300:]
turns = []
for line in lines:
    try:
        o = json.loads(line)
        msg = o.get('message', {})
        if msg.get('role') == 'user':
            content = msg.get('content', '')
            if isinstance(content, list):
                content = ' '.join(p.get('text','') for p in content if isinstance(p,dict))
            if content.strip():
                turns.append(content.strip()[:300])
    except: pass
print('\n---\n'.join(turns[-10:]))
" <path-to-jsonl>
```

Only run the JSONL drill-down if: (a) another session file is present AND (b) you need context beyond what the session state file provides. Do not run it by default.

### Step 1: Read the handoff report

Glob `scripts/output/session-handoff-*.md` for timestamped handoffs, and also check for legacy `scripts/output/session-handoff.md`.

**If only one file exists:** read it — it is the most direct summary from the previous session.

**If multiple exist:** read ALL handoffs from the current day (same `YYYYMMDD` prefix as today) automatically — do not ask first. Older handoffs (prior days) can be skipped unless the most recent day has none. Each handoff you read will become its own section in the Step 7 briefing (see "Previous Sessions" format below). After presenting all sessions, ask the user which one to continue.

### Step 2: Check uncommitted changes

Run `git status` and `git diff --stat`.

Identify:
- Modified files (what areas of the codebase were touched)
- Untracked files (new features/files added)
- Staged vs unstaged changes

If there are changes beyond what the handoff report describes, note them — they may represent work done after the report was written.

### Step 3: Recent commits

Run `git log --oneline -10`.

Summarize what the last few commits accomplished. Note the gap between committed work and uncommitted work.

### Step 4: Check memory

Read `memory/MEMORY.md` and scan for entries relevant to what's pending. Read the most important linked files (especially feedback and project memories). Don't read everything — just what matters for what's next.

**Past decision lookup:** If the user asks about a specific past decision (a chosen name, acronym, option picked, etc.) and the handoffs + memory don't contain it — grep the JSONL transcripts before asking the user to repeat themselves. The transcripts are the ground truth. Search with:

```bash
# Find your project's JSONL directory first (see Step 0.5 note on encoded path)
grep -ao '"text":"[^"]*<keyword>[^"]*"' <path-to-jsonl> | sed 's/"text":"//;s/"$//' | head -20
```

Do not surface "I can't find it" until you've checked the transcripts.

### Step 5: Verify cost-aware mode

Check that you are running as **Sonnet** (not Opus). If you detect you are Opus, warn the user immediately:

```
⚠️ COST WARNING: This session is running on Opus. For cost efficiency, restart with Sonnet selected.
Opus should only be used as a subagent for frontier reasoning tasks.
```

If running as Sonnet, confirm briefly: `✅ Running as Sonnet (cost-aware mode active)`

All subagents launched this session must use `model: "sonnet"` or `model: "haiku"` unless an explicit Opus escalation is triggered by a clearly frontier reasoning task.

### Step 6: Reconstruct the active problem

**Always run this step**, even if the handoff looks clean. This is the crash-recovery backstop.

Look at the most recently touched code to infer what problem was actively being solved:

1. Run `git diff HEAD --stat` to identify the most-changed files
2. For the top 2-3 most modified files, run `git diff HEAD -- <file> | head -120` to read the actual changes

From this, synthesize:
- **What was being built or fixed** (the feature or bug)
- **What state it was in** (complete, mid-implementation, or broken)
- **What the likely next action was** (the thing the user would have typed next)

If the handoff already covers this clearly, be brief. If the session crashed with no clean handoff, this becomes the primary recovery signal.

### Step 7: Present the briefing

Output a concise briefing in this format:

```
## Session Briefing

### Model
[Sonnet ✅ or Opus ⚠️ — with cost warning if Opus]

### Product
[One line — what this is, from handoff or CLAUDE.md]

### Previous Sessions
[One block per handoff read. If only one handoff, label it "Last Session".
If multiple same-day handoffs, label each by timestamp + one-line topic:]

**Session A — YYYY-MM-DD ~HH:MM · [topic]**
- Done: [bullet summary]
- Pending: [bullet summary]

**Session B — YYYY-MM-DD ~HH:MM · [topic]**
- Done: [bullet summary]
- Pending: [bullet summary]

### Other Active Sessions
[If other session files exist in scripts/active-sessions/ — list each with what they're working on
and files active. Flag any file conflicts. If none, omit this section entirely.]

### Uncommitted Changes
[If any beyond what handoffs describe — otherwise omit]

### Stopped Mid-Task
[If any handoff has a "Stopped Mid-Task" field — surface it HERE, before Pending.
Exact task, where it was left, what to do first.]

### Pending (combined)
[Merge pending items from all sessions into one list, deduped]

### Key Reminders
[Any feedback memories that apply — budget discipline, git workflow, etc.]

### Active Problem (crash recovery)
[What the code diffs reveal was actively being worked on — feature/bug, state, likely next action.
Always show this section.]

### Continue which session?
[If multiple sessions: list them and ask the user to pick.
If only one: omit this section and end with "Ready for instructions."]
```

Keep it tight. The user wants to glance at this and know exactly where things stand.

### Step 8: Update your session state file

After presenting the briefing, update your session state file with the actual task you're starting:

```bash
echo "instance: session-<your-timestamp>
started: <start-time>
repo: <repo-name>
working-on: <first task from briefing>
files-active: (updating as work begins)
last-action: $(date '+%Y-%m-%d %H:%M')" > scripts/active-sessions/session-<your-timestamp>.md
```

Update `working-on` and `files-active` as your focus shifts during the session. This is the signal other instances will read.
