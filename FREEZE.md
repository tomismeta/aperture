# Freeze notice

Aperture is frozen as of 2026-12-23. It is no longer developed or maintained.

## Why

Aperture was built to solve the attention and notification problem for people working with parallel coding agents: surfacing which agent needs a response, what can wait, and how to return to the right session.

That first-order problem is now handled by the core agent tools and UI harnesses themselves. Current harnesses provide native notification centers, agent status and attention views, pending-request UI, and direct session navigation. A separate cross-harness attention and notification layer no longer has a distinct problem to solve. Building one now would primarily duplicate native host behavior or require replacing host-owned notification surfaces.

## Scope

This repository freezes the Aperture monorepo, its historical CLI/TUI, runtime, adapters, lab and design work, and the published `@tomismeta/aperture` and `@tomismeta/aperture-core` packages.

## What this means

- No new features, releases, packages, or adapter work.
- Existing tags, releases, GitHub assets, and published package versions remain available and installable.
- Nothing is unpublished or deleted.
- These artifacts are provided as-is and are not actively maintained.
