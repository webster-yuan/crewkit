---
description: View role-agent mapping — shows which ECC agents are assigned to each Worker role, with available/missing/fallback annotations.
---

# /crewkit:skills — Role-Agent Mapping

Scan the available agent/skill pool and show which ECC agents are assigned to each Worker role.

## What It Shows

```
BA (Requirements)       → crewkit built-in
Architect (Design)      → ✅ code-architect  ✅ architect  ✅ code-explorer
UX (Design)             → crewkit built-in
Coder (Implementation)  → ✅ planner  ✅ tdd-guide  ✅ code-reviewer  ✅ typescript-reviewer
Tester (Verification)   → ✅ e2e-runner  ✅ security-reviewer

Legend: ✅ available  ⚠️ missing (fallback)  🔄 using built-in
```

## How It Works

1. List all available agents/skills from the environment
2. Map each to crewkit roles using the ECC integration table
3. For missing agents, show the fallback strategy
4. Suggest install for missing agents that would improve execution quality
