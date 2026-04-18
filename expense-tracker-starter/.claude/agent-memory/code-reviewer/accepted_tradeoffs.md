---
name: Accepted trade-offs and intentional decisions
description: Decisions documented as intentional that should not be re-flagged in future reviews
type: project
---

## Do not flag
- **"Freelance Work" typed as "expense" / categorized as "salary"**: Intentional data inconsistency left in place by design for the course starter project. Documented in CLAUDE.md.
- **No test suite**: Vite + ESLint only. No jest/vitest configured. Not a gap to flag.
- **`Date.now()` as transaction id**: Simple and appropriate for a single-user UI with no persistence layer. Collision risk is theoretical; do not flag unless a real-time multi-user scenario is introduced.
- **No global state library**: App is the single source of truth by design. Prop drilling at this component depth is intentional and correct.
