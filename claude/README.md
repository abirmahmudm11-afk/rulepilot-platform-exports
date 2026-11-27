# RulePilot for Claude Code — v1.6.0

Claude Code plugin-format adaptation of RulePilot's six portable core skills: RulePilot Core, Everything+ Intelligence, Memory Continuity, Authorized Security Testing, Change Reporting, and Capability Acquisition & Remix.

Install: use this folder with the supported Claude Code plugin workflow. The plugin manifest is at .claude-plugin/plugin.json and skills are under skills/.

The `knowledge-library/` folder contains a persistent index, entry template, operating guide and changelog. Search it before repeating research; save validated methods with provenance and version history. The starter index is empty until reusable entries are added.

This package does not transfer ChatGPT connectors, OAuth sessions, tools, account permissions, browser profiles or background runtime. Claude Code needs its own authorized tools and connectors. For shared Claude/Gemini/ChatGPT continuity, configure a user-controlled shared repository and each platform's own authorized read/write integration; automatic sync is not included.

Security testing is limited to exact targets the user owns or is explicitly authorized to test. No credential theft, authentication bypass, persistence, exfiltration or destructive testing.

Copyright (c) 2026 Abir Mahmud. All rights reserved. No license is granted. Public visibility is not a grant of reuse rights.
