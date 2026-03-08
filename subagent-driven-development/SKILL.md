---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development

Execute plan by dispatching a fresh subagent per task.

**Core principle:** Fresh subagent per task = clean context, no pollution between tasks.

## When to Use

- Have an implementation plan
- Tasks are mostly independent
- Want to stay in this session (vs. executing-plans for parallel session)

## The Process

1. **Read plan file** — extract all tasks with full text, create TodoWrite
2. **Per task:**
   - Dispatch implementer subagent (see `./implementer-prompt.md`) with full task text + context
   - Answer any questions before subagent proceeds
   - Mark task complete in TodoWrite
3. **Repeat until all tasks complete**

## Key Rules

- Provide full task text to subagent — don't make them read the plan file
- Answer questions before letting subagent proceed
- One subagent at a time (no parallel implementers — conflicts)
- Never start on main/master without explicit user consent

## When Subagent Fails

Dispatch a fix subagent with specific instructions. Don't try to fix manually (context pollution).
