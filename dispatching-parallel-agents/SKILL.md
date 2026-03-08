---
name: dispatching-parallel-agents
description: Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies
---

# Dispatching Parallel Agents

## Overview

When you have multiple independent problems, investigating them sequentially wastes time. Dispatch one agent per independent domain and let them work concurrently.

**Use when:**
- 2+ independent problems with different root causes
- Each can be understood without context from others
- No shared state between investigations

**Don't use when:**
- Problems are related (fixing one might fix others)
- Agents would edit the same files

## The Pattern

### 1. Identify Independent Domains

Group problems by what's broken — each domain is independent.

### 2. Create Focused Agent Tasks

Each agent gets:
- **Specific scope:** One file or subsystem
- **Clear goal:** What to accomplish
- **Constraints:** What NOT to change
- **Expected output:** What to return

### 3. Dispatch in Parallel

```typescript
Task("Fix subsystem A failures")
Task("Fix subsystem B failures")
Task("Fix subsystem C failures")
// All three run concurrently
```

### 4. Review and Integrate

When agents return:
- Read each summary
- Verify fixes don't conflict
- Integrate all changes

## Good Agent Prompts

1. **Focused** — one clear problem domain
2. **Self-contained** — all context needed to understand
3. **Specific about output** — what should the agent return?

**Too broad:** "Fix all the tests" — agent gets lost
**Specific:** "Fix the 3 failures in subsystem-a.test.ts" — focused scope

## After Agents Return

1. Review each summary — understand what changed
2. Check for conflicts — did agents edit same code?
3. Run full verification — verify all fixes work together
