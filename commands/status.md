---
description: View project progress — reads current-state.md and INDEX.md, renders status panel with active features, worker progress, blockers, and elapsed time.
---

# /crewkit:status — Project Status

Read `memory/session/current-state.md` and `docs/INDEX.md`, render a status panel.

## What It Shows

```
┌─ crewkit Status ──────────────────────────┐
│                                            │
│  Active Features (2)                       │
│  ├── audit-log [M] Tester running ⏱️ 45m   │
│  └── role-perm [M] Architect designing ⏱️ 12m │
│                                            │
│  Blocked (1)                               │
│  └── export-csv — Waiting for API key      │
│                                            │
│  Recently Completed                        │
│  └── dark-mode [M] — 2026-07-10 ⏱️ 62m    │
│                                            │
│  Next Checkpoint: audit-log → Gate 2       │
└────────────────────────────────────────────┘
```

## Details

For each active feature, show:
- Feature name and level (S/M/L)
- Current phase and which Worker is active
- Cumulative time spent
- Link to docs in INDEX

For blockers, show:
- What's blocked
- What's needed to unblock
- How long it's been blocked

## Worker Time Tracking

Show per-worker time breakdown from `current-state.md`.
