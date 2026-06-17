# CLAUDE.md

This file provides guidance to Claude Code when working in the crewkit repository itself.

## Project Overview

crewkit is a Claude Code skill that implements a multi-role Agent collaboration
framework. This repo is the skill source — install it to `~/.claude/skills/crewkit/`
or share via GitHub.

**v0.6.0**: ECC Integration — role execution quality delegated to ECC agents
(code-architect, tdd-guide, code-reviewer, e2e-runner, security-reviewer).
crewkit focuses on document persistence, role-isolated memory, and human gates.

## Repo Structure

```
crewkit/
├── SKILL.md              # Skill definition (entry point for Claude Code)
├── README.md             # GitHub-facing README
├── LICENSE               # MIT
├── install.sh            # Unix install script
├── install.ps1           # Windows install script
├── references/           # Detailed reference docs (loaded on demand)
│   ├── ecc-integration.md  # crewkit↔ECC bridge (NEW v0.6.0)
│   ├── workflow.md         # S/M/L flow, phases, rejections
│   ├── workers.md          # Worker definitions, Dispatch Protocol
│   ├── gates.md            # Quality Gates + Human Gates + Security trigger
│   ├── memory.md           # Memory System rules
│   └── collaboration.md    # Parallel collaboration rules
├── templates/            # Files copied into user projects on init
│   ├── CLAUDE.md         # Project template (PM protocol reference)
│   ├── docs/             # Doc templates per role
│   └── memory/           # Memory file templates
└── .gitignore
```

## Working on crewkit

When editing crewkit itself:
- **SKILL.md** is the main file — it defines what Claude does when the skill activates
- **references/** are loaded on demand by SKILL.md
- **templates/** are scaffold files copied by `/crewkit:init`
- **ecc-integration.md** is the bridge document — defines crewkit↔ECC mapping

## Conventions

- SKILL.md should be self-contained enough to drive PM behavior without requiring reads of reference files
- Template files should be kept in sync with SKILL.md when protocols change
- README.md targets GitHub visitors — explain why, not just what
- Role execution quality is delegated to ECC agents; crewkit does NOT hand-write role prompts
