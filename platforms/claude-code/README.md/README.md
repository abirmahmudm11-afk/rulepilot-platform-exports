# RulePilot Claude Code Plugin — v1.7.0

Portable Claude Code plugin for the RulePilot orchestration framework. Installs as a native Claude Code plugin with skills and slash commands.

## Installation

Extract this folder and open Claude Code in the same directory, or add `./platforms/claude-code/` as a plugin path.

```bash
# In your Claude Code workspace:
# Claude Code discovers skills and commands from this package automatically.
```

## Features

- **6 portable core skills**: rulepilot-core, everything-plus-intelligence, memory-continuity, authorized-security-testing, change-reporting, capability-acquisition-remix
- **3 new RulePilot skills**: intent-context, intent-and-example-understanding, comprehensive-execution
- **4 slash commands**: /plan, /research, /audit, /release
- All skills include valid YAML frontmatter with `name` and `description`

## Structure

```
platforms/claude-code/
├── .claude-plugin/plugin.json
├── README.md
├── commands/
│   ├── plan.md
│   ├── research.md
│   ├── audit.md
│   └── release.md
├── skills/
│   ├── rulepilot-core/SKILL.md
│   ├── everything-plus-intelligence/SKILL.md
│   ├── memory-continuity/SKILL.md
│   ├── authorized-security-testing/SKILL.md
│   ├── change-reporting/SKILL.md
│   ├── capability-acquisition-remix/SKILL.md
│   ├── intent-context/SKILL.md
│   ├── intent-and-example-understanding/SKILL.md
│   └── comprehensive-execution/SKILL.md
```

## Shared Knowledge Library

This plugin references the shared knowledge library at `knowledge-library/` at the repository root. See `knowledge-library/README.md` for provenance and search-before-research instructions.

## Safety & Rights

- Copyright (c) 2026 Abir Mahmud. All rights reserved.
- No open-source license is granted. Public visibility is not a grant of reuse rights.
- Security testing is limited to targets you own or have explicit written authorization to test.
- Skills are procedural instructions only; they do not create tools, permissions, or authentication.
- Claude Code, Gemini CLI, and ChatGPT do not automatically share memory or files.

## Version

1.7.0
