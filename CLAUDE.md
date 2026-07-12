# CLAUDE.md

This file provides guidance to Claude Code when working in the crewkit repository itself.

## Project Overview

crewkit is a **Claude Code plugin** that implements a multi-role Agent collaboration
framework. Install via npm (`npm install -g crewkit`) or git clone to
`~/.claude/skills/crewkit/`.

**v0.7.0**: Upgraded from Skill to Plugin — each Worker role (BA/Architect/UX/Coder/Tester)
is now a dedicated Agent with enforced tool permissions. Added 6 real slash commands.
ECC agents provide execution methodology; crewkit provides orchestration + document persistence.

## Repo Structure

```
crewkit/
├── SKILL.md              # PM orchestration manual (entry point)
├── README.md             # GitHub-facing README
├── LICENSE               # MIT
├── package.json          # npm package manifest (NEW v0.7.0)
├── agent.yaml            # Plugin manifest (NEW v0.7.0)
├── install.sh / install.ps1
├── agents/               # Worker Agent definitions (NEW v0.7.0)
│   ├── ba.md             #   [Read, Grep, Glob, Write]
│   ├── architect.md      #   [Read, Grep, Glob, Bash, WebSearch, WebFetch]
│   ├── ux.md             #   [Read, Grep, Glob, Write, Bash]
│   ├── coder.md          #   [Read, Grep, Glob, Write, Edit, Bash]
│   └── tester.md         #   [Read, Grep, Glob, Write, Edit, Bash]
├── commands/             # Slash command definitions (NEW v0.7.0)
│   ├── init.md           #   /crewkit:init
│   ├── status.md         #   /crewkit:status
│   ├── resume.md         #   /crewkit:resume
│   ├── review.md         #   /crewkit:review
│   ├── skills.md         #   /crewkit:skills
│   └── help.md           #   /crewkit:help
├── references/           # Detailed reference docs (loaded on demand)
│   ├── ecc-integration.md  # crewkit↔ECC bridge
│   ├── doc-model.md        # Document model: Header, INDEX, in-place updates (NEW v0.7.0)
│   ├── workflow.md         # Scene→operation mapping, doc paths, memory, Gates
│   ├── workers.md          # Worker definitions, Dispatch Protocol
│   ├── gates.md            # Quality Gates + Human Gates + Security trigger
│   ├── memory.md           # Memory System rules
│   └── collaboration.md    # Parallel collaboration rules
├── docs/                 # Project documentation
│   └── EVOLUTION.md      # Evolution history v0.5→v0.6→v0.7 (NEW v0.7.0)
├── templates/            # Files copied into user projects on init
│   ├── CLAUDE.md         # Project template (PM protocol reference)
│   ├── docs/             # Doc templates per role + INDEX template
│   └── memory/           # Memory file templates
└── .gitignore
```

## Working on crewkit

When editing crewkit itself:
- **SKILL.md** is the main file — it defines PM's orchestration behavior
- **agents/** define each Worker's tool permissions and system prompt
- **commands/** define slash command behavior
- **references/** are loaded on demand by SKILL.md
- **templates/** are scaffold files copied by `/crewkit:init`
- **docs/EVOLUTION.md** documents the version evolution and design rationale

## Conventions

- SKILL.md should be self-contained enough to drive PM behavior
- Template files should be kept in sync with SKILL.md when protocols change
- README.md targets GitHub visitors — explain why, not just what
- agents/ define tool restrictions (what each role can touch)
- ECC agents define execution methodology (how each role thinks)
