---
name: full-walk
description: Run the project's one full check of everything and deal with what it finds. Use once before a direct session closes, or once when a section or round closes. Never for a single change.
---

# The full walk

1. Run the full walk `CLAUDE.md` names under "Commands", on the built result and on the published link if there is one.
2. Fix what it finds, each fix checked with the skill `check-step`. In a coordinated build, report the findings to the coordinator.
3. Say what was run, its counts, what was fixed and what is left.
