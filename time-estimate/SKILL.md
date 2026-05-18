---
name: time-estimate
description: Use before heavy operations (large file scans, multiple subagents, long bash commands) - presents estimated execution time, token usage, and parallel subagent count, lets user choose proceed/split/background/cancel
---

# Time Estimate

## Overview

Before any heavy operation, present an estimate of execution time,
token usage, and parallelism. Let the user decide whether to proceed,
split into smaller pieces, run in background, or cancel.

## When to Use

Trigger ANY of these conditions:

- Subagent dispatch (especially parallel)
- 5+ file modifications planned
- Recursive operations on large dirs (`grep -r .`, `find /`)
- Operations involving network/API calls in loops
- Build, test, or compile commands likely > 30s
- Long bash commands (e.g., full repo analysis)
- User explicitly asks "how long will this take?"

**Do NOT trigger for:**
- Single file Read / Edit / Write
- Quick git status / log / diff
- Single targeted grep / find with narrow scope

## Output Tiers (Adapt to Operation Weight)

### Tier 1: Quick (< 10 seconds)

Single line, no choice prompt:
```
(quick: ~5s)
```

### Tier 2: Medium (10s — 5 min)

Estimate + operation breakdown:
```
Estimated: ~2 minutes
  Operations: 3 file edits, 2 bash commands
```

Then proceed with the standard plan approval (y/go).

### Tier 3: Heavy (5+ min, OR subagents, OR parallelism)

Full breakdown with 4-choice prompt:
```
Estimated: ~8 minutes (heavy)
  Time: ~8 minutes
  Subagents: 3 in parallel
  Tokens: ~30k input, ~15k output
  Operations: 5 file edits, 4 bash commands

Choose:
  y/go → execute as planned
  s    → split into smaller atomic operations
  b    → background (run async, notify when done)
  c    → cancel
```

## Estimation Heuristics

### Time

| Operation | Estimate |
|-----------|----------|
| Read / Write / Edit | 3-5 seconds |
| Bash (read-only) | 2-3 seconds |
| Bash (build/install) | 10-60 seconds (varies wildly) |
| Bash (test suite) | 30s-10min (project dependent) |
| Subagent (haiku, simple task) | 30-90 seconds |
| Subagent (sonnet, complex task) | 1-5 minutes |
| Parallel subagents | max(individual times) + ~10s coordination |

### Tokens

| Source | Estimate |
|--------|----------|
| Per file read | ~1k-10k tokens (file size dependent) |
| Per subagent input | ~2k-10k (prompt + context) |
| Per subagent output | ~1k-5k (typical) |
| Per turn output | ~500-2000 tokens |

### Confidence

State confidence when uncertain:
- "high" — done this exact thing before
- "medium" — similar pattern, some variance expected
- "low" — depends heavily on external factors (network, DB size, test runtime)

When confidence is low, give a range: "~3-15 minutes"

## Choice Handling

### `y` / `go` — proceed

Execute the planned operations exactly. No deviation.

### `s` — split

Decompose the heavy operation into smaller atomic units. For each unit:
1. Estimate independently
2. Re-present each as Tier 1/2/3
3. Execute one at a time, with approval per unit

Example:
```
Original: "Refactor auth across 8 files" (Estimated: 12 minutes)

Split proposal:
  1. Refactor auth/middleware.ts (~2 min)
  2. Refactor auth/session.ts (~2 min)
  3. Refactor auth/oauth.ts (~3 min)
  4. Update 5 caller files (~5 min)

Approve split? y/n
```

### `b` — background

Use `run_in_background: true` for the operation:
- For Bash: pass `run_in_background: true` parameter
- For Agent: pass `run_in_background: true` parameter
- Continue with other work while it runs
- Notify user when complete (system delivers notification)

State which task ID to track:
```
Started in background. Task ID: abc123
You'll be notified when complete. Continuing with other work.
```

### `c` — cancel

Stop. Discuss alternatives with user. Do not execute the operation.

## Workflow

1. Identify operation weight (count files, subagents, estimated time)
2. Choose appropriate tier (1/2/3)
3. Output estimate in correct format
4. For Tier 3: wait for user choice
5. Execute according to choice

## Rules

1. NEVER skip estimation for operations meeting trigger conditions
2. ALWAYS round time to friendly units (~30s, ~2 min, ~10 min — not ~127s)
3. ALWAYS show confidence when low or range expected
4. NEVER overstate confidence — uncertainty is honest
5. PREFER conservative estimates (slightly over) — surprises hurt more than waiting

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| "Should be quick" without numbers | Always give a number, even rough |
| Underestimating subagent latency | Subagents take 30s+ even for trivial tasks |
| Forgetting parallelism reduces wall time | 3 parallel × 1min = 1min wall, not 3min |
| Hiding low confidence | State range and reason when uncertain |
| Skipping estimate for "obvious" heavy operations | Subagent dispatch is always Tier 3 |

## Red Flags — STOP

- "It's hard to estimate, I'll just run it" → give a range, confidence low
- "User won't care about the estimate" → they care, especially for heavy ops
- "Subagent is fast, no need to estimate" → subagent latency is always meaningful
- "I'll guess high so I don't get blamed" → be honest, calibration matters
