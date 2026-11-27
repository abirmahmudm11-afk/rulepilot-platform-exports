# RulePilot Platform Exports — v1.5.0

This repository contains two platform-specific adaptations: `claude/` is a Claude Code plugin and `gemini/` is a Gemini CLI extension. Both include the same five portable core skills: RulePilot Core, Everything+ Intelligence, Memory Continuity, Authorized Security Testing, and Change Reporting.

Install Claude Code by using the extracted `claude/` folder with its supported plugin workflow.

Install Gemini CLI with `gemini extensions install ./gemini`.

**Important:** these are skill/instruction packages, not clones of ChatGPT's runtime; ChatGPT connectors, OAuth sessions, tools, account permissions, browser sessions and background execution do not transfer. Each platform requires its own tools and approvals.

Security testing is limited to exact targets the user owns or is explicitly authorized to test; no credential theft, authentication bypass, persistence, exfiltration or destructive testing.

**Rights:** Copyright (c) 2026 Abir Mahmud. All rights reserved. No license is granted. Public visibility is not a grant of reuse rights.
