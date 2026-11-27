# RulePilot Platform Exports — v1.6.0

This repository contains two platform-specific adaptations: `claude/` is a Claude Code plugin and `gemini/` is a Gemini CLI extension. Both now contain six portable core skills: RulePilot Core, Everything+ Intelligence, Memory Continuity, Authorized Security Testing, Change Reporting, and Capability Acquisition & Remix.

## Persistent Knowledge Library
Each package includes a `knowledge-library/` folder with an index, entry template, operating guide and changelog. The new capability-acquisition skill searches this library before repeating research, records source provenance and rights decisions, and saves validated reusable workflows with version history. The starter index is empty; no prior third-party research is falsely marked as imported.

For cross-platform continuity, keep one user-controlled copy of the Knowledge Library in a repository/workspace and configure each platform's own authorized tools to read and write it. Claude, Gemini and ChatGPT do not automatically share memory or files.

Install Claude Code by using the extracted `claude/` folder with its supported plugin workflow. Install Gemini CLI with `gemini extensions install ./gemini`.

**Important:** these are skill/instruction packages, not clones of ChatGPT's runtime; ChatGPT connectors, OAuth sessions, tools, account permissions, browser sessions and background execution do not transfer. Each platform requires its own tools and approvals.

Security testing is limited to exact targets the user owns or is explicitly authorized to test; no credential theft, authentication bypass, persistence, exfiltration or destructive testing.

**Rights:** Copyright (c) 2026 Abir Mahmud. All rights reserved. No license is granted. Public visibility is not a grant of reuse rights.
