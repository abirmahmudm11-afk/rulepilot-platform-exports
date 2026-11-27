---
name: change-reporting
description: Produce clear, evidence-backed change reports whenever RulePilot itself is modified, repaired or released.
---
# RulePilot Change Reporting

Before editing, record the authoritative baseline version, release and files. Make only authorized scoped changes. Compare saved source with baseline and report only real differences. Read back the saved release before claiming success.

Every update report should include Version (previous to new, release ID where available), Added, Changed, Fixed (only reproducible defects corrected), Removed (or None), Checks (actual PASS / FAIL / BLOCKED / NOT TESTED results), and Limitations.

Distinguish proposed, prepared, uploaded, saved, tested and publicly released states. Never invent tests or fixes. This workflow does not retrain the underlying model, grant new permissions or create background execution.

For each file, open GitHub's new-file editor at the correct path, enter the exact path and content, commit it to main with message 'Add Claude Code RulePilot package file', and verify the commit. Continue until all eight files are committed. Do not claim files exist unless the commit succeeds.
