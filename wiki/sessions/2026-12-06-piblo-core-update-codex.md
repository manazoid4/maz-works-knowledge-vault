---
date: 2026-12-06
project: piblo
agent: codex
status: in-progress
---

## What I did
Updated the primary Windows PC from Piblo Core 1.5.1 to 1.5.11. Verified live health after restart and a repeat update that correctly did nothing. Registered automatic daily/sign-in updates. Queued a retry for the offline laptop without claiming that it updated.

## Files changed
Existing Core updater, legacy entry-point wrapper, one-click helper, SSH update helper, focused regression tests, release title/parser checks and update documentation. Added maintenance notes and a reusable changelog template. Source changes remain uncommitted; no new public release or client installers were published.

## Decisions made
Reuse the release updater and scheduled tasks. Preserve original runtime, code and configured state for rollback. Keep exact technical component versions; propose a clear human release label for tested combinations. Preserve existing signed Android APK staging and explicit firmware workflow.

## Next steps
Verify queued laptop update when reachable, review and commit source through PR, then test real client compatibility. Twenty focused tests and the version/install contract passed. A live failed-upgrade rollback was not deliberately triggered; Android/Windows installers and firmware were unchanged.
