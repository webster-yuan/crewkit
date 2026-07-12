---
description: Quick reference — displays a cheat sheet with all commands, change level summary, and workflow overview.
---

# /crewkit:help — Quick Reference

Display a cheat sheet for crewkit.

## Output

```
┌─ crewkit v0.7.0 ──────────────────────────┐
│                                            │
│  Commands                                  │
│  /crewkit:init      Initialize project     │
│  /crewkit:status    View project progress  │
│  /crewkit:resume    Resume last session    │
│  /crewkit:review    Audit rogue changes    │
│  /crewkit:skills    View role-agent map    │
│  /crewkit:help      This reference         │
│                                            │
│  Change Levels                             │
│  S — Bug fix, config (≤2 files)            │
│      PM → Coder → self-test                │
│  M — New feature (2-5 files)               │
│      PM → 1-2 workers → Coder → Tester    │
│  L — New module, architecture change       │
│      BA → Architect∥UX → Coder → Tester   │
│                                            │
│  Your Role (Supervisor)                    │
│  1. Describe your feature to PM            │
│  2. Confirm at Gate 0 (scope)              │
│  3. Confirm at Gate 1 (plan) [M/L only]    │
│  4. Accept at Gate 2 (delivery)            │
│                                            │
│  Architecture: crewkit → ECC agents        │
│  Docs: references/                         │
└────────────────────────────────────────────┘
```
