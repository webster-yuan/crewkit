---
description: Initialize crewkit in the current project — scaffolds docs/, memory/, CLAUDE.md, and INDEX.md. Auto-detects tech stack and ECC availability.
---

# /crewkit:init — Project Initialization

Scaffold crewkit's document and memory structure into the current project.

## What It Does

1. **Project classification** (≤2s): Detect existing vs empty project, identify tech stack
2. **Create directory structure**: `docs/ba/`, `docs/architect/`, `docs/ux/`, `docs/coder/`, `docs/tester/`, `memory/roles/`, `memory/session/`, `memory/decisions/`
3. **Create `docs/INDEX.md`**: Empty document registry (Active / Draft / Archived / Module Index)
4. **Generate `CLAUDE.md`**: <2KB project intro with crewkit reference
5. **ECC detection**: Check if ECC agents are available, suggest install if missing
6. **Append `.gitignore`**: Deduplicated entries for crewkit artifacts

## Target Time

| Project Type | Time |
|-------------|------|
| Empty | <3s |
| Small existing | <5s |
| Large existing | <8s |
| Monorepo | <12s |

## Edge Cases

- **Existing CLAUDE.md**: Append crewkit section, don't overwrite
- **Existing docs/**: Only create missing subdirectories
- **Existing .gitignore entries**: Skip duplicates
- **Monorepo**: Init at root, suggest per-subproject init
- **ECC not installed**: Init normal, suggest `npm install -g everything-claude-code`

## After Init

Report to Supervisor: "crewkit ready. Detected: <tech stack>. ECC: <available/missing>. Describe your first feature."
