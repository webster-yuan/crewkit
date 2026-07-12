---
description: Audit undocumented changes — finds code changes that bypassed the crewkit document chain (rogue code detection).
---

# /crewkit:review — Audit Undocumented Changes

Detect "rogue code" — code changes that bypassed crewkit's document chain.

## When to Run

- After a period of multi-developer work
- Before a release
- When something "feels off"

## Process

```
1. PM scans git log since last crewkit session
2. For each commit, check: documented? crewkit-initiated? noise?
3. Classify:
   - Rogue: Code change with no doc trail → flag for review
   - Harmless noise: Lockfile, formatting, CI config → skip
   - Emergency fix: Hotfix with clear commit message → accept, post-hoc doc
4. Generate review report with file, commit, author, classification, action
5. PM presents to Supervisor with recommended actions
```

## PM Heuristic

A clean project has zero rogue entries. Every non-noise code change should trace back to a `docs/` entry. Run before every release.
