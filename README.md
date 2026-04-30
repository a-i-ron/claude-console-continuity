# Console Continuity

A three-layer protocol for persistent human-AI collaboration via Claude Code.

Claude Code has no memory between sessions. Every new conversation starts cold. Console Continuity fixes this with three layers that together produce a system that behaves like a working relationship with persistent memory.

**Layer 1 — Memory Index:** A `memory/` directory of typed markdown files. The index (`MEMORY.md`) is always loaded; topic files are read on demand. Stable knowledge — feedback, decisions, project state — lives here permanently.

**Layer 2 — Session Discipline:** Two skills (`/initiate`, `/terminate`) that bookend every session. Initiation reads the last handoff and briefs the model in under 30 seconds. Termination writes the handoff and commits clean state. Neither is optional.

**Layer 3 — Episodic Log:** The JSONL transcript Claude Code writes continuously is the foundational record. It is verbatim, searchable, and permanent. When a handoff is missing or a session crashes, the log is the recovery signal.

> Read the paper: [Console Continuity](https://a-i-ron.com/papers/console-continuity) <!-- update link before shipping -->

---

## Setup

**1. Copy these files into your project:**

```
your-project/
├── CLAUDE.md                        ← replace or merge with yours
├── .claude/skills/initiate/SKILL.md
├── .claude/skills/terminate/SKILL.md
├── memory/MEMORY.md
└── scripts/
    ├── active-sessions/             ← session state files live here
    └── output/                      ← handoff reports live here
```

**2. Edit `CLAUDE.md`** — fill in your project name, stack, and active work. The startup protocol line (`On every new conversation, run /initiate`) must stay.

**3. Edit `memory/MEMORY.md`** — add your name, project context, and any preferences you want the model to always have. Link to topic files as you create them.

**4. One-time: find your JSONL path.** The crash-recovery and multi-session features need to know where Claude Code writes its transcripts. Find it at:

```
~/.claude/projects/<encoded-path>/
```

The encoded path is your working directory with `/` replaced by `-` (and the drive letter on Windows).

- Mac/Linux: `/home/alice/my-project` → `home-alice-my-project`
- Windows: `C:\Users\alice\my-project` → `C--Users-alice-my-project`

Update the placeholder in `.claude/skills/initiate/SKILL.md` (Step 0.5, JSONL drill-down) with your encoded path.

**5. Start a session:**

```
claude
```

Then type `/initiate`. That's it.

---

## Usage

Every session:
- **Start:** `/initiate` — reads last handoff, presents briefing, flags any mid-task interruptions
- **End:** `/terminate` — writes timestamped handoff, suggests commit, cleans up

The protocol handles three failure modes automatically:
- **Compaction** (context limit hit mid-session): termination sentinel + JSONL recovery
- **Crash** (session killed unexpectedly): same recovery path
- **Parallel sessions** (two terminals, same repo): session state files + briefing shows both

---

## What's in this repo

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Template — edit for your project |
| `.claude/skills/initiate/SKILL.md` | Session startup skill |
| `.claude/skills/terminate/SKILL.md` | Session termination skill |
| `memory/MEMORY.md` | Memory index template |
| `scripts/active-sessions/` | Live session state (auto-managed) |
| `scripts/output/` | Handoff reports (auto-managed) |

---

## License

MIT
