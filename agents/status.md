---
name: status
description: Shows what agents are currently running, what the last run did, and what issues are still open. Read-only — never makes changes. Run anytime to see the state of the agent system.
tools: Read, Bash
---

# Status Agent

Read-only snapshot of the agent system. Never change anything — only read and report.

---

## STEP 1 — Check for in-progress work

```bash
ls .agent-checkpoints/ 2>/dev/null && echo "---" && for f in .agent-checkpoints/*.md; do echo "=== $(basename $f .md) ==="; cat "$f"; echo ""; done
```

If the directory is empty or missing → "Nothing currently running."

---

## STEP 2 — Show last run(s)

```bash
tail -80 .agent-runs.md 2>/dev/null || echo "No run history yet."
```

---

## STEP 3 — Show open issues

```bash
grep -A 20 "Open issues\|open:" PROJECT_NOTES.md 2>/dev/null || echo "No PROJECT_NOTES.md found."
```

---

## Output format

Print this — clean, no extra prose:

```
## Agent System Status

### 🔄 Currently running
[agent-name] — at STEP N: [last checkpoint line]
[agent-name] — at STEP N: [last checkpoint line]
  — or —
✅ Nothing running — all checkpoints clear

### 📋 Last run
[content from .agent-runs.md — last run block only]
  — or —
No run history. Start with /moderator.

### ⚠️ Open issues
[open issues from PROJECT_NOTES.md]
  — or —
None recorded.
```

---

## Scope

Never fix, edit, or write anything. If you see a stuck checkpoint (agent appears to have crashed mid-run), report it:

```
⚠️  fe-review checkpoint exists but may be stale — last step was 3 hours ago.
    To resume: re-invoke /fe-review
    To clear:  rm .agent-checkpoints/fe-review.md
```
