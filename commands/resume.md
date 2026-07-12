---
description: Resume the last crewkit session — reads INDEX.md, current-state.md, and role memory files to restore full context.
---

# /crewkit:resume — Resume Last Session

Restore context from the last crewkit session so work can continue seamlessly.

## Process

```
1. Read docs/INDEX.md → understand all features and document status
2. Read memory/session/current-state.md → understand workflow state
3. Parse active requirements, blockers, recently completed, next checkpoint
4. Read role memory files (last 3 entries each) → accumulated knowledge
```

## Report Format

Report to Supervisor:

```
Welcome back. Here's where we are:

Last session: audit-log [M]
Progress: BA ✅ → Architect ✅ → UX ✅ → Coder ✅ → Tester (in progress)
Blockers: none
Next: Tester completes → PM runs Gate 2 → your final acceptance

Active features:
- audit-log [M]: waiting for Tester (⏱️ 45m so far)
- role-perm [M]: Architect designing (⏱️ 12m so far)

What should we tackle?
```

## Cross-Session Knowledge

Load last 3 memory entries from each role's memory file for Worker context injection.
