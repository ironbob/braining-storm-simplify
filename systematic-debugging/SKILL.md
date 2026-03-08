---
name: systematic-debugging
description: Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes
---

# Systematic Debugging

## Overview

Random fixes waste time and create new bugs.

**Core principle:** ALWAYS find root cause before attempting fixes. Symptom fixes are failure.

## The Iron Law

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

## The Four Phases

### Phase 1: Root Cause Investigation

**BEFORE attempting ANY fix:**

1. **Read Error Messages Carefully** — don't skip past errors; read stack traces completely
2. **Reproduce Consistently** — can you trigger it reliably? If not → gather more data
3. **Check Recent Changes** — git diff, recent commits, new dependencies, config changes
4. **Gather Evidence in Multi-Component Systems** — add diagnostic logging at each component boundary, run once to find WHERE it breaks, then investigate that layer
5. **Trace Data Flow** — where does bad value originate? Keep tracing up the call stack until you find the source. Fix at source, not at symptom.

### Phase 2: Pattern Analysis

1. Find working examples in the same codebase
2. Compare against reference implementation (read COMPLETELY, don't skim)
3. List every difference, however small

### Phase 3: Hypothesis and Testing

1. **Form Single Hypothesis** — "I think X is root cause because Y"
2. **Test Minimally** — smallest possible change, one variable at a time
3. **Verify** — did it work? Yes → Phase 4. No → form NEW hypothesis, don't add more fixes

### Phase 4: Implementation

1. **Reproduce the issue** — simplest possible reproduction
2. **Implement Single Fix** — address root cause, ONE change at a time, no bundled refactoring
3. **Verify Fix** — issue actually resolved? No regressions?
4. **If Fix Doesn't Work** — return to Phase 1. If 3+ fixes failed → question the architecture

**If 3+ Fixes Failed:** Each fix revealing a new problem elsewhere = wrong architecture. Stop and discuss fundamentals before attempting more fixes.

## Red Flags — Return to Phase 1

- "Quick fix for now, investigate later"
- "Just try changing X and see if it works"
- "It's probably X, let me fix that"
- "I don't fully understand but this might work"
- Proposing solutions before tracing data flow
- "One more fix attempt" when already tried 2+

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "Issue is simple, don't need process" | Simple issues have root causes too. |
| "Emergency, no time for process" | Systematic is FASTER than guess-and-check. |
| "Multiple fixes at once saves time" | Can't isolate what worked. Causes new bugs. |
| "One more fix attempt" (after 2+) | 3+ failures = architectural problem. |

## Supporting Techniques

- **`root-cause-tracing.md`** — trace bugs backward through call stack
- **`defense-in-depth.md`** — add validation at multiple layers after finding root cause
- **`condition-based-waiting.md`** — replace arbitrary timeouts with condition polling
