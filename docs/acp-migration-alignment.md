# ACP Migration Alignment — Subspace Agent Harness

**Date:** 2026-08-15
**Status:** Aligned — pre-planning. This document records the decision and required pre-reading. Implementation planning happens in the next session.
**Audience:** An agent (or human) with **zero prior context**. Read this whole document, then investigate the references in §6 before proposing any plan.

---

## 1. What this is about

Subspace is a desktop app (Electron + Rust sidecar + React renderer) whose primary interface for using coding agents is **AgentPane** — a custom chat UI that drives agent CLIs headlessly. Today it supports two agents in AgentPane via bespoke, hand-built protocol adapters:

- **Claude Code** — driven in one-shot print mode (`claude -p … --output-format stream-json`, stdin closed, one process per turn, resume via `-r`). Bidirectional needs (approvals, AskUserQuestion, interrupts) are rebuilt out-of-band via an MCP permission-prompt tool, hook drop-files, magic stderr markers, and SIGINT/SIGKILL. ~15.3k non-test lines.
- **Codex** — driven via a persistent `codex app-server` JSON-RPC session from `electron/codex-agent-host.cjs` (~7.9k lines; plus a second, unwired TypeScript reference adapter). Deep feature surface: fork, rollback, compact, elicitation, requestUserInput, goals, prewarm pool, hooks-readiness gate. ~15.9k lines total. Wire shape reverse-engineered, pinned (docs-only) to codex-cli 0.130.0.

Both adapters feed a **provider-neutral canonical event layer** (~4.6k lines): a 51-kind `AgentEvent` union (`canonical-events.ts`), a pure-fold projector to `CanonicalPaneSnapshot`, and an `AgentAdapter` contract where unsupported operations must throw `AdapterUnsupportedError`. AgentPane and all UI consume **only** canonical types — never adapter internals. This canonical layer is the asset; the per-agent wire-protocol code is the liability.

**The decision:** adopt the **Agent Client Protocol (ACP)** as Subspace's standard way to drive agents, following the precedent set by the `zeronsh/comet` project — with one deliberate exception (Codex, see §3).

## 2. Why (the evidence)

- **comet (zeronsh/comet)** is a multi-agent controller that supports Claude Code, Codex, Cursor, Grok, Hermes, and Pi through **one shared ACP client** (~5.8k lines total for six agents; each agent is a ~50-line declarative spec). They previously maintained bespoke Claude stream-json and Codex app-server adapters (~4,300 lines) — the same road Subspace is on — and **deleted them** in Aug 2026 in favor of ACP adapters. Their decision record is required reading (§6).
- Zed's official `claude-agent-acp` adapter wraps the Claude **Agent SDK**, which itself spawns the `claude` CLI and speaks stream-json to it. So the undocumented, drifting stream-json layer is maintained by Anthropic (in the SDK) and the ACP translation by the adapter maintainers — nobody wins by owning that layer themselves (independent bespoke bridges, e.g. `Xuanwo/acp-claude-code`, ended up deprecated in favor of the official adapter).
- The key asymmetry driving our phasing: **for Claude Code we are on the bad protocol** (print-mode one-shots; ACP is a straight upgrade — persistent sessions, in-band `session/request_permission`, `session/cancel`, steering, `session/load`/`fork`). **For Codex we are already on the good protocol** (`codex app-server` is the very surface `codex-acp` wraps; migrating would insert a middleman and narrow our feature surface).

## 3. Alignment points (the decisions)

1. **Build one ACP client** ("AcpAdapter") that implements the existing `AgentAdapter` contract and translates ACP `session/update` traffic into our existing 51-kind canonical event vocabulary. **No UI changes**: AgentPane, projector, accumulator, approvals UI, and stats already consume only canonical events. comet's `normalize.rs` (~850 lines for all agents) is the scope reference.
2. **Codex stays exactly as it is** — on the native app-server host. Do **not** migrate it now. Revisit only when `codex-acp` demonstrably reaches parity on fork / rollback / compact / elicitation / requestUserInput / goals, or we upstream extensions covering them.
3. **Phasing:**
   - **Phase 1 — ACP client + OpenCode.** Build the AcpAdapter and ship **OpenCode** as its first agent (low-risk pilot; OpenCode already has an AgentPane icon/pane type but no chat adapter today — pure upside, no regression risk). Proves the client end-to-end against our canonical layer.
   - **Phase 2 — Claude Code → ACP** via `@agentclientprotocol/claude-agent-acp`. Deletes the process-per-turn machinery: kill-and-respawn AskUserQuestion, drop-file approvals, stderr-fabricated permission events, `SUBSPACE_APPROVAL_REQUEST` markers. Gated on the verification checklist in §7.
   - **Phase 3+ — the long tail:** Cursor (`cursor-agent acp`), Grok (`grok agent stdio`), Hermes (`hermes acp`), Pi (`pi-acp`), and others — each is a small declarative spec on the shared client.
4. **Gap-filling ladder** when ACP can't or won't carry something we need (in order; escalate only when the previous rung fails):
   1. **Extend via the protocol's escape hatches** — `_meta` fields and `_`-prefixed custom methods/notifications are legal ACP surface that other clients ignore (precedent: comet's `_session/steering`; claude-agent-acp's own goal and session-failure extensions). For hook visibility: fork the adapter, register passthrough SDK hook callbacks, emit e.g. `_subspace/hook_progress`.
   2. **Subspace-owned side-channels** — our hooks are *our* scripts in a `CLAUDE_CONFIG_DIR` we manage; they can report to Subspace directly (file/socket) and the AcpAdapter merges that lane into canonical events. The memory UI can work against a *stock* adapter this way.
   3. **Thin fork of the adapter** — cheap when the delta is one extension; upstream PRs are the exit strategy.
   4. **Bespoke native-protocol adapter** — last resort, and a **per-agent** decision, never per-feature. Discipline: never run native + ACP simultaneously for the same agent (we already live with a two-implementation split on Codex; don't create more).
5. **Hooks clarification (why "we lose nothing" is basically true for Claude):** our hooks are standard Claude Code hooks; they run inside the CLI regardless of who spawns it, and `claude-agent-acp` loads multi-level settings (user/project/local/enterprise). The approval plumbing (MCP permission-prompt tool + drop-files) is **not** hooks — it's a print-mode workaround, replaced wholesale by `session/request_permission`. Hook *visibility* (our `hook.execution.*` transcript chips currently fed by `--include-hook-events`) is the one item needing rung 1 or 2 of the ladder. Subspace memory has **critical custom UI riding on hooks** — treat hook-event visibility as a hard requirement of Phase 2, not a nice-to-have.
6. **Accepted tradeoffs:** version coupling moves from "chase CLI wire drift" to "chase adapter release cadence" (pinned adapter versions; PR upstream when blocked). Usage/rate-limit depth is thinner over ACP (`usage_update` is a context gauge; per-turn usage from the settled prompt response) — assess in the spike. Existing guardrails (agent canary, committed shape registries, `check-type-coverage`, `provider.shape.unsupported` telemetry) apply to the ACP surface unchanged.

## 4. Where the current code lives

Repo: **`joenandez/subspace-alpha`**, branch **`development`** (⚠️ `main` is stale since 2026-03; always use `development`). The app is Electron (`electron/`) + Rust sidecar (`src-tauri/`) + React renderer (`src/`).

| Area | Path |
|---|---|
| Canonical event union (51 kinds) | `src/domains/agent/canonical-events.ts` |
| Projector (pure fold) + accumulator | `src/domains/agent/canonical-event-projector*.ts` |
| Adapter contract (`AgentAdapter`, `AdapterUnsupportedError`) | `src/domains/agent/adapters/index.ts` |
| Adapter architecture rules + "adding a new adapter" checklist | `src/domains/agent/adapters/README.md` |
| Claude bespoke adapter (to be replaced in Phase 2) | `src/domains/agent/adapters/claude-code/` (`headless*.ts`) |
| Claude spawn/flags/hook-script writer (Rust) | `src-tauri/src/commands/agent_chat.rs` (`build_claude_command_with_session_context`), `src-tauri/src/agent_config/claude.rs` |
| Codex production host (stays) | `electron/codex-agent-host.cjs` (+ `codex-programmatic-tool-normalizer.cjs`) |
| Codex reference TS adapter (unwired, contract-proof) | `src/domains/agent/adapters/codex/` |
| Electron↔sidecar transport | `electron/sidecar.cjs` |
| The UI that must not change | `src/domains/agent/components/AgentPane.tsx` |
| Capabilities/model catalog | `src/domains/agent/adapters/capabilities.ts`, `adapters/*/capabilities.ts` |
| Canary / shape registries | `scripts/agent-canary/`, `src-tauri/agent-shapes/` |

## 5. Open design questions for the planning session

- **Process home for the ACP client:** Rust sidecar (like Claude today), Electron main (like Codex today), or renderer-adjacent? Note comet runs everything in one engine process; we currently split across three runtimes. The ACP client is a child-process manager + JSON-RPC client — pick one home and document why.
- **AcpAgentSpec shape:** per-agent declarative config (binary, args, npx fallback, env overrides, install probing, model catalog enrichment, effort-ladder mapping, steering mode) — mirror comet's `AcpAgentSpec` fields.
- **Permission-mode mapping:** our `plan`/`acceptEdits`/`default`/`bypassPermissions` cycle onto ACP session modes / config options per agent.
- **Restore strategy:** keep transcript-JSONL cold-restore (files are still written by the CLIs under ACP) vs `session/load` replay — probably both, as today.
- **Model discovery:** adopt comet's wire-first pattern (probe `session/new`, read `model` config-option choices; static catalogs as enrichment/fallback).

## 6. Required reading / repos to investigate BEFORE planning

**The protocol**
- ACP spec + schema: https://agentclientprotocol.com (JSON-RPC 2.0, newline-framed over stdio; `initialize` → `session/new`/`session/load` → `session/prompt`; `session/update` notifications; `session/request_permission`; `session/cancel`; `session/set_config_option`; `_meta`/`_`-prefixed extensibility)
- Org + adapters: https://github.com/agentclientprotocol — especially:
  - https://github.com/agentclientprotocol/claude-agent-acp (npm `@agentclientprotocol/claude-agent-acp`; successor of `@zed-industries/claude-code-acp`; wraps the Claude Agent SDK; has SettingsManager, session load/fork, permission modes, subagent transcript forwarding, goal + session-failure extensions)
  - https://github.com/agentclientprotocol/codex-acp (for the Codex parity watch only — we are NOT migrating Codex now)

**The precedent (study hardest)**
- https://github.com/zeronsh/comet — the whole reason for this direction. Key files:
  - `docs/research/acp.md` — their ACP decision record: protocol surface used, steering extension, permission auto-accept nuances, model-discovery-over-the-wire, accepted deltas from deleting bespoke adapters
  - `docs/research/harness.md` — historical record of the bespoke stream-json/app-server adapters they deleted (~4,300 lines) — i.e., our current architecture, documented post-mortem
  - `crates/harness/src/lib.rs` — the `Harness` trait (≈ our `AgentAdapter`)
  - `crates/harness/src/acp/mod.rs` — shared `AcpHarness` + per-agent `AcpAgentSpec` (binary/args/npx-fallback/effort mapping/steering mode)
  - `crates/harness/src/acp/normalize.rs` — the ~850-line ACP→canonical-event normalization (scope reference for our AcpAdapter)
  - `crates/harness/src/acp/cursor.rs` — per-agent model-picker enrichment example

**Ecosystem context**
- Zed's announcement (why claude-agent-acp exists): https://zed.dev/blog/claude-code-via-acp
- Zed ACP agent registry (which agents serve ACP natively, incl. OpenCode): https://zed.dev/acp
- Direct stream-json→ACP bridge in Go (reference if we ever need rung 4 for Claude): https://github.com/beyond5959/acp-adapter
- Cautionary tale (independent bridge, deprecated into the official adapter): https://github.com/Xuanwo/acp-claude-code

**Phase 1 target**
- OpenCode: https://github.com/sst/opencode — **verify** its native ACP serve command and advertised capabilities (session modes, model config options, permission requests) as the first investigation task. Subspace already has an `open_code` pane type + icon and an `opencode_adapter.rs` transcript reader on the Rust side.

## 7. Verification checklist (the spike gating Phase 2)

Run `claude-agent-acp` under a prototype AcpAdapter and confirm, with fixtures:

- [ ] Hooks in our managed `CLAUDE_CONFIG_DIR` load and run (settings sources; `CLAUDE_CONFIG_DIR`/`SUBSPACE_*` env passthrough)
- [ ] Hook-event visibility path chosen and proven (adapter fork emitting `_subspace/*` notifications, or side-channel from our own hook scripts) — **hard requirement** (memory UI)
- [ ] `session/request_permission` round-trip → our `approval.*` canonical events, incl. question-shaped requests (AskUserQuestion) → `question.requested/resolved`
- [ ] Plan-mode round trip (ExitPlanMode → permission request; plan content fidelity vs our PendingPlan UI)
- [ ] Model aliases advertised via config options — incl. whether `opusplan` survives; effort ladder mapping to our `low…max` + Ultrathink-style prompt transforms
- [ ] Per-model token usage + rate-limit data available (vs today's `result.modelUsage` / unified rate-limit shape) — quantify the regression, decide if acceptable or needs an extension
- [ ] Subagent/background-execution fidelity (adapter forwards nested subagent transcripts — map to our `background.execution.*` / provenance suppression)
- [ ] `session/load` restore fidelity vs our transcript-JSONL cold restore
- [ ] Steering extension (`_session/steering`) behavior — this is a net-new capability for us
- [ ] Interrupt via `session/cancel` (+ SIGTERM/SIGKILL escalation) matches our synthetic-interrupt UX
- [ ] OpenRouter/Meta routing survives (env passthrough of `ANTHROPIC_BASE_URL` etc. through adapter → SDK → CLI)
- [ ] Adapter version pinning + npx fallback strategy; canary + shape registry wired to the ACP surface

## 8. Line-count economics (for the skeptic in the room)

| | Today | After full plan |
|---|---|---|
| Claude Code | ~15.3k bespoke non-test lines | deleted → shared ACP client + spec |
| Codex | ~15.9k (kept — deliberate) | unchanged |
| Shared canonical layer | ~4.6k | unchanged (the asset) |
| New agents (OpenCode, Cursor, Grok, Hermes, Pi, …) | not possible without ~15k each | ~50–100-line spec each on one shared client |

comet ships six agents on ~5.8k harness lines total. Our AcpAdapter will land somewhat larger (richer canonical vocabulary + extension/side-channel lanes) but in that order of magnitude.
