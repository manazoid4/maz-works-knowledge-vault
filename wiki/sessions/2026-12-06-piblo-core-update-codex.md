---
date: 2026-12-06
project: piblo
agent: codex
status: in-progress
---

## What I did
Updated both PCs to Core 1.5.11. Verified laptop health, canonical runtime ownership, repeat no-op and automatic update registration at 22:39:46. Laptop required explicit working GitHub/Python executables and pip fallback. User preference saved: GPT Terra agents, maximum two concurrently.

## Files changed
Existing Core updater, legacy entry-point wrapper, one-click helper, SSH update helper, focused regression tests, release title/parser checks and update documentation. Added maintenance notes and a reusable changelog template. Source changes remain uncommitted; no new public release or client installers were published.

## Decisions made
Reuse the release updater and scheduled tasks. Preserve original runtime, code and configured state for rollback. Keep exact technical component versions; propose a clear human release label for tested combinations. Preserve existing signed Android APK staging and explicit firmware workflow.

## Next steps
Fix app supervisor/update coordination: Windows beta.3 restarted the old launcher during maintenance. Closing the app allowed the updated canonical service to start. Subsequent remote app reopening was blocked by execution policy; the app remains closed and compatibility unverified. Terra reports 26 focused tests passing, without watchdog coverage. Refresh final updater copies and release candidate after fixing coordination, then review source through PR. Full live failed-upgrade rollback was not deliberately induced. Android/Windows binaries and firmware remain unchanged.
