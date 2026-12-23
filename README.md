> **Frozen (2026-12-23).** This project is no longer developed or maintained. The attention and notification problem it addressed is now handled by the core agent tools and UI harnesses themselves. Existing releases and npm packages remain installable. See [FREEZE.md](./FREEZE.md).

<div align="center">

# Aperture

**The human-attention system for agent work.**

[![npm aperture](https://img.shields.io/npm/v/%40tomismeta%2Faperture?label=npm&color=2563eb)](https://www.npmjs.com/package/@tomismeta/aperture)
[![npm core](https://img.shields.io/npm/v/%40tomismeta%2Faperture-core?label=npm%20core&color=0f766e)](https://www.npmjs.com/package/@tomismeta/aperture-core)
[![license](https://img.shields.io/badge/license-MIT-6f42c1)](./LICENSE)
[![docs](https://img.shields.io/badge/docs-architecture%20overview-475569)](./docs/product/architecture-overview.md)

<img src="docs/assets/demo.gif" alt="Aperture demo" width="1100">
<p></p>
</div>

**Agent work runs in parallel. Human attention stays finite.**

Aperture is the human-attention system for people working with agents, with
Claude Code as the primary product path and OpenCode as a supported integration.
It keeps work that needs a person in one place, decides what belongs `now`, what
can wait until `next`, and what should stay `ambient`, then carries the response
back into the same loop.

This documentation describes the `0.10.0` product and Core SDK. The npm badges
show the currently published versions; the release notes below describe changes
and migration requirements.

## Getting Started

There are three clean ways to start:

- **Use the product now**
  - install `@tomismeta/aperture`
  - run `aperture`
  - connect Claude Code or OpenCode and use the TUI
- **Build with the SDK**
  - install `@tomismeta/aperture-core`
  - embed `ApertureCore` in-process inside your own host, workflow, or UI
- **Review a captured session**
  - use `aperture --capture` or `pnpm session:export`
  - prepare an offline-review artifact with `pnpm session:review`
  - inspect it through the Lab review loop

If you need to send external work into a running Aperture product instance, the
optional local HTTP ingress path is documented in
[Host-Neutral Ingestion Contract](./docs/product/host-neutral-ingestion-contract.md).

## Install The Product

Install the CLI/TUI product:

```bash
npm install -g @tomismeta/aperture
```

Launch Aperture:

```bash
aperture
```

If you use Claude Code, Aperture prepares Claude on first launch. Restart
Claude Code after the first run and confirm `/hooks` loaded.

If you want OpenCode, run:

```bash
opencode serve --port 4096
opencode attach http://127.0.0.1:4096
```

Then launch Aperture:

```bash
aperture
```

## Use The SDK

Package: `@tomismeta/aperture-core`

```bash
npm install @tomismeta/aperture-core
```

The SDK loop is intentionally small:

`ApertureEvent in via core.publish(...) or SourceEvent in via core.publishSourceEvent(...) -> AttentionFrame / AttentionView out -> AttentionResponse in`

See [packages/core/README.md](./packages/core/README.md).

## What You Get

With `@tomismeta/aperture`:

- a local CLI/TUI product
- one shared attention surface for Claude Code and OpenCode, plus opt-in experimental Codex support
- `now`, `next`, and `ambient` lanes for human attention
- approvals, follow-ups, failures, and blocked work in one place
- doctor, config, debug, completion, and uninstall commands
- replayable capture bundles for troubleshooting real sessions

With `@tomismeta/aperture-core`:

- the deterministic judgment engine inside Aperture
- a small public SDK loop
- a pure `/evaluator` entrypoint for claim-to-decision judgment
- a host-neutral `/kernel` entrypoint for event-to-observation judgment
- advanced `/semantic` and `/trace` entrypoints for adapter and explanation consumers

## The Loop

```text
+-----------+    +-------------+    +-------------+    +-------------+    +-------------+
|  Arrive   | -> |  Translate  | -> |    Judge    | -> |    Show     | -> |   Respond   |
|  events   |    |    facts    |    |  attention  |    |   surface   |    |   action    |
+-----------+    +-------------+    +-------------+    +-------------+    +-------------+

agent hooks       explicit facts      does this         what the          operator decision
and server        from raw payloads   deserve           operator          carried back
events                                attention now?    actually sees     to the tool
```

If you only remember one thing, remember this:

`agent events in -> attention surface out -> human response back`

## Current Integrations

### Claude Code

- tool-aware permission frames
- post-tool failure awareness
- non-blocking completion awareness
- waiting and input-needed awareness
- follow-up handoff when Claude ends a turn with a real question

### OpenCode

- permission approvals from the server and terminal path
- structured `question.asked` prompts
- lightweight awareness when OpenCode is blocked waiting for a human reply
- fallback reply handling for follow-up text questions when supported by the server event stream

### Codex (experimental)

- product opt-in through `aperture codex connect --global` and `aperture --codex`
- App Server supervision through `pnpm codex:run` and `pnpm codex:start`
- stdio, websocket, and Unix-socket App Server transport paths from source
- stock Codex CLI hooks for approvals, permission requests, and lifecycle
  awareness
- end-to-end approval routing proven for supported request families
- broader interruption coverage still depends on what Codex App Server externalizes as requests

### Pi (experimental, source-only)

- Pi extension-event mapping into Aperture `SourceEvent`
- optional tool-call hold policy through the Aperture response loop
- intentionally not wired into the published product launcher yet

Claude Code is the primary live product path. OpenCode remains supported, Codex
is opt-in and experimental, and Pi remains source-only.
Omarchy is a separate focused OMP delivery channel: its self-contained plugin
ships a signed worker and OMP extension and does not require the Aperture CLI or
runtime to be installed.

## Common Product Commands

```bash
aperture
aperture --capture
aperture doctor
aperture config
aperture debug
aperture completion zsh
aperture surface --stdio --label desktop-attention
aperture --version
aperture help
aperture help opencode
aperture help codex
aperture help uninstall
```

## From Source

If you want to work on the repo directly:

```bash
git clone git@github.com:tomismeta/aperture.git
cd aperture
pnpm install
pnpm release:check
```

To launch the product from source:

```bash
pnpm aperture
```

Repo-level examples and capture-review quickstarts live in
[examples/README.md](./examples/README.md).

## Package Boundaries

- [`@tomismeta/aperture`](https://www.npmjs.com/package/@tomismeta/aperture)
  - the product
  - CLI/TUI
  - local runtime
  - integration setup and troubleshooting
- [`@tomismeta/aperture-core`](https://www.npmjs.com/package/@tomismeta/aperture-core)
  - the SDK
  - deterministic judgment engine
  - event/frame/response loop

## Links

- Product package: [`@tomismeta/aperture`](https://www.npmjs.com/package/@tomismeta/aperture)
- SDK package: [`@tomismeta/aperture-core`](https://www.npmjs.com/package/@tomismeta/aperture-core)
- Product release notes: [docs/releases/aperture-v0.10.0.md](./docs/releases/aperture-v0.10.0.md)
- SDK release notes: [docs/releases/aperture-core-v0.10.0.md](./docs/releases/aperture-core-v0.10.0.md)
- Architecture overview: [docs/product/architecture-overview.md](./docs/product/architecture-overview.md)
- Host-neutral ingestion contract: [docs/product/host-neutral-ingestion-contract.md](./docs/product/host-neutral-ingestion-contract.md)
- Attention judgment doctrine: [docs/engine/attention-judgment-doctrine.md](./docs/engine/attention-judgment-doctrine.md)
- Core SDK guide: [packages/core/README.md](./packages/core/README.md)
- Product package guide: [packages/aperture/README.md](./packages/aperture/README.md)
- Examples: [examples/README.md](./examples/README.md)
