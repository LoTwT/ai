---
name: make-it-poteto
description: >-
  Manual invocation only. Use ONLY when the user explicitly invokes this skill
  for the current request (e.g. /make-it-poteto, $make-it-poteto, or asking to
  use "make-it-poteto" / "poteto skill"). Never auto-trigger on task
  similarity; merely mentioning, quoting, or discussing @poteto or this skill
  is not an invocation. Purpose: @poteto's "delusional" extreme-goal
  engineering workflow.
---

# Make It Poteto

If the user did not explicitly invoke `make-it-poteto` (or `"poteto skill"`) for the current request, stop and ignore this skill. A reply that selects items or clarifies scope continues the same invocation.

## Prompts

1. Make this 100x faster
2. Delete half the codebase without breaking anything
3. Turn every bug we've ever fixed into a property test
4. Find all implicit invariants, formally prove them or find counterexamples

## How to Run

- If the user did not specify which item(s) to run, show the numbered list above and ask them to pick one or more numbers (and target scope if ambiguous).
- Execute only the selected item(s). Keep the goal ambitious, verify with real evidence (benchmarks, tests, or runnable counterexamples), and do not cheat by deleting tests, silently dropping behavior, or fabricating results.
- If the extreme target hits a real ceiling, state the bottleneck and the best verified result honestly.
