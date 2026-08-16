# Agent-Agnostic Hooks: Implementation Plan

> Status: proposal (research complete 2026-08-15). Companion document:
> [harness-research.md](./harness-research.md) — the per-harness factual findings, capability
> matrix, and prior-art assessment this plan is built on.

## 1. What we're building and why it will work

An open-source library — **Utah** (**U**niversal **T**ransferable **A**gent **H**ooks; CLI: `utah`,
npm: `@joenandez/utah`, repo: `github.com/joenandez/utah`) — that lets a user define lifecycle hooks
**once**, in Claude Code's exact hooks format, and have them run with normalized semantics across
nine harnesses: Claude Code, Codex CLI, Pi, Grok Build, Hermes, DeepSeek Harness (dsh), Devin
CLI, OpenCode, and Prime Agent. Subspace consumes it to make memory work everywhere (SessionStart
context injection first); the world gets the missing component type of Agent Plugins 1.0.

The research says the timing is right:

- **The wire format has already converged on Claude Code's.** Codex cloned it; Devin CLI and
  Grok Build read `.claude/settings.json` directly; DeepSeek ships an official Claude-hooks
  bridge; Hermes accepts the same output contract under different event names. We are
  standardizing a de-facto standard, not inventing one.
- **Agent Plugins 1.0 explicitly left hooks out** ("until their formats converge") — so a clean
  neutral spec is the invited next move, with Agent Skills (Anthropic format → neutral spec →
  ~40 products) as the adoption playbook.
- **No one occupies the niche.** claude-mem proved the abstraction privately (~90k★); Sondera and
  Clash built security-flavored versions; nobody shipped a general-purpose "one hooks.json,
  N harnesses" runtime.

### Scope

**In (v1):** five events — `SessionStart`, `UserPromptSubmit`, `Stop`, `PreToolUse`,
`PostToolUse` — with `command`-type hooks, matchers, timeouts, blocking, silent context
injection (`additionalContext`), `updatedInput`, and the Claude exit-code/JSON-stdout contract.

**Out (v1, revisit later):** the other ~26 Claude events; `http`/`mcp_tool`/`prompt`/`agent`
handler types (accept-and-warn in the parser); cloud Devin (no hook surface — documented
API/playbook workaround only); Windows (v1.1); ACP-client integration.

## 2. User-facing design

### 2.1 One config, familiar shape

Users write exactly what they'd write for Claude Code, in a neutral location:

```
<project>/.agents/hooks.json     # project scope (committable)
~/.agents/hooks.json             # user/global scope
```

```json
{
  "$schema": "https://agenthooks.dev/schema/v1.json",
  "hooks": {
    "SessionStart": [
      { "hooks": [{ "type": "command", "command": "subspace-memory session-start", "timeout": 30 }] }
    ],
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [{ "type": "command", "command": "./guard.sh" }] }
    ]
  }
}
```

Per-agent overrides live where users expect them, merged in this precedence (highest last):
`~/.agents/hooks.json` → `.agents/hooks.json` → agent-native config (`.claude/settings.json`,
`.codex/hooks.json`, `.devin/hooks.v1.json`, `.grok/hooks/`, `.opencode/`, `.pi/`,
`.prime/agent/`, Hermes `config.yaml`). Native configs always win for their own agent — we never
fight the harness. An optional `"agents": {"codex": {...}}` block in hooks.json allows per-agent
tweaks without touching native files.

### 2.2 Hook scripts see one contract: Claude Code's

Regardless of harness, a user's hook script receives Claude-shaped stdin JSON
(`hook_event_name`, `session_id`, `cwd`, `tool_name`, `tool_input`, `prompt`, `source`,
`stop_hook_active`, ...) plus normalization extras:

- `agent_hooks: { "agent": "codex", "agent_version": "0.148.0", "native_event": "PreToolUse", "capabilities": {...} }`
  so scripts can branch on host and discover degradations at runtime.
- Env vars: both `CLAUDE_PROJECT_DIR` (compat — maximizes reuse of existing hook scripts) and
  `AGENT_HOOKS_*` equivalents (`AGENT_HOOKS_AGENT`, `AGENT_HOOKS_PROJECT_DIR`,
  `AGENT_HOOKS_EVENT`).

And they respond with Claude's output contract: exit 0/2 semantics, JSON stdout with
`decision`, `hookSpecificOutput.additionalContext`, `permissionDecision`, `updatedInput`,
`systemMessage`, `continue`. The runtime translates to whatever the host understands and
**degrades loudly**: a capability the host can't honor (e.g., blocking UserPromptSubmit on Grok)
produces a structured warning in the dispatcher log and, where possible, a `systemMessage`.

### 2.3 Install experience

```
npx utah install            # detect installed harnesses, install shims for all
npx utah install --agent codex,opencode
npx utah doctor             # verify shims, versions, trust status; print capability matrix
npx utah exec --agent <a> --event <E>   # the dispatcher (called by shims, not humans)
```

`install` is idempotent, additive (never clobbers user hooks in native configs — it appends
clearly-marked shim entries), and reversible (`uninstall`).

## 3. Architecture

### 3.1 Language and leverage decisions

**TypeScript (Node ≥20, no Bun requirement), MIT license.** Reasons: three targets *require*
in-process TS (OpenCode plugins, Pi extensions, Prime extensions — Pi loads TS via jiti); dsh is
TS; npm is the distribution channel every harness's users already have; claude-mem proved the
pattern in TS. The Rust `coding-agent-hooks` crate is the only credible fork base and would cost
us the in-process adapters. We build the (small) core fresh and vendor where noted:

- **Vendor/fork** `opencode-claude-hooks` (MIT) as the OpenCode adapter starting point.
- **Pattern-source** cchooks / claude-hooks-sdk for the typed author-facing SDK.
- **Study** Sondera's enforcement matrix + claude-mem's install UX; publish later as a
  **rulesync** target for distribution.

### 3.2 The trampoline model

One design decision drives everything: **compile-time translation of user hooks into N native
dialects is a trap** (N× drift surface, no way to normalize semantics like parallel-merge rules
or output caps). Instead, `install` writes exactly **one native shim per event per harness** —
a "trampoline" — and all real logic lives in our dispatcher:

```
harness native hook config            our runtime                        user hooks
┌─────────────────────────┐   ┌──────────────────────────────┐   ┌──────────────────┐
│ .codex/hooks.json:      │   │ agent-hooks exec             │   │ .agents/hooks.json│
│  SessionStart →         │──▶│  1. read native stdin        │──▶│  matched hooks    │
│  "agent-hooks exec      │   │  2. normalize → Claude shape │   │  run in parallel, │
│   --agent codex         │   │  3. discover+merge configs   │◀──│  Claude contract  │
│   --event SessionStart" │◀──│  4. merge results            │   └──────────────────┘
└─────────────────────────┘   │  5. denormalize → host dialect│
                              └──────────────────────────────┘
```

For Tier C harnesses (OpenCode, Pi, Prime, dsh) the "native shim" is a small in-process
plugin/extension we ship that calls the same dispatcher (as a library import where possible,
child process otherwise), so semantics stay identical.

Benefits: user edits to hooks.json apply instantly (no re-install); uniform matcher/timeout/
merge/output-cap semantics everywhere; a single place to fix when a harness changes; trivially
testable core.

### 3.3 Packages (monorepo)

```
packages/
  spec/                 # JSON Schema + spec text (versioned; published to agenthooks.dev)
  core/                 # config discovery/merge, matcher engine, executor, normalizer/denormalizer
  cli/                  # install / uninstall / doctor / exec
  adapter-claude/       # settings.json shim writer (mostly passthrough)
  adapter-codex/        # .codex/hooks.json shim + dialect deltas (trust flow, commandWindows)
  adapter-devin/        # .devin/hooks.v1.json shim
  adapter-grok/         # .grok/hooks/*.json shim + camelCase stdin normalization + 5s-timeout workaround
  adapter-hermes/       # config.yaml shell-hook entries + event-name mapping (pre_tool_call, pre_llm_call, pre_verify)
  adapter-opencode/     # in-process TS plugin (vendored from opencode-claude-hooks, hardened)
  adapter-pi/           # in-process TS extension (session_start, input, tool_call, tool_result, agent_settled)
  adapter-prime/        # thin wrapper re-exporting adapter-pi with .prime paths
  adapter-dsh/          # config for @deepseek-ai/dsh-hooks-claude-code bridge + gap shims
  sdk/                  # typed hook-author SDK (cchooks-style contexts) — optional sugar
  testkit/              # conformance fixtures + fake-harness + e2e drivers (public, reused by CI sentinel)
```

Each adapter implements one interface:

```ts
interface HarnessAdapter {
  id: AgentId;
  detect(): Promise<Detection | null>;              // installed? version? config paths?
  install(opts): Promise<InstallResult>;            // write shim(s), idempotent
  uninstall(opts): Promise<void>;
  capabilities(version: string): CapabilityMatrix;  // per-event: inject/block/rewrite/continue
  normalize(raw: unknown, event: HookEvent): NormalizedInput;    // host stdin → Claude shape
  denormalize(result: MergedResult, event: HookEvent): HostOutput; // Claude shape → host reply
}
```

The **capability matrix is data, not prose**: a versioned JSON artifact in `spec/`, rendered into
docs, asserted by e2e tests (drift between declared and observed capabilities fails CI), and
exposed to hook scripts at runtime. Initial values: see research doc §4.

### 3.4 Semantics the core must normalize (from the Claude contract)

- Exit codes: 0 = success, 2 = block, anything else = non-blocking error. Exit 0 never approves.
- Stdout parsing: JSON iff first non-whitespace char is `{`; plain stdout injects into context
  only for SessionStart/UserPromptSubmit.
- Parallel execution of all matched hooks; merge = most restrictive wins
  (`deny > ask > allow`); all `additionalContext` values concatenated in order.
- `UserPromptSubmit.additionalContext` must be nested under `hookSpecificOutput` (top-level is
  ignored — we replicate, and `doctor` warns on the common mistake).
- `updatedInput` replaces the entire tool input object; last-finisher wins.
- Stop loop protection: propagate `stop_hook_active`, enforce the 8-consecutive-block cap
  ourselves on hosts that lack it.
- Timeouts: default 600 s per hook (host-specific ceilings respected — e.g. Grok's 5 s native
  timeout means our trampoline must respond fast and run user hooks with its own budget;
  where the host would kill us, we degrade to async + next-turn injection and say so in the
  capability matrix).
- Output caps: 10,000 chars with overflow-to-file, matching Claude.
- Matchers: exact / `|`,`,` lists / unanchored JS regex — one engine in core, used everywhere.

## 4. Phased delivery

Each phase ends with: green CI at coverage gate, e2e matrix green, capability matrix updated,
a tagged release, and a written retro of harness quirks discovered (fed into the sentinel's
knowledge base, §6).

### Phase 0 — Foundations & verification spike (~1–2 weeks)

1. Repo scaffold (pnpm monorepo, vitest + v8 coverage, changesets, strict TS, CI).
2. **Spec v0.1**: JSON Schema for hooks.json (five events, command type), written normative text
   for input/output/exit-code/merge semantics — copied faithfully from Claude's documented
   behavior, with our extensions (`agent_hooks` stdin block, `agents` override key) marked.
3. Core: config discovery/merge, matcher engine, executor (spawn, stdin feed, stdout/stderr
   capture, timeout, kill-tree), result merger. ≥95% coverage here — this is the crown jewel.
4. **Verification spike** for the eight ⚠️ unknowns in research doc §6 (Codex `allow`/`ask`,
   Grok stdin casing + SessionStart injection, OpenCode/Pi stop-continue, dsh bridge config,
   Devin precedence, Hermes CLI-mode shell hooks, Claude plugin packaging). Each answer becomes
   a recorded fixture in `testkit/` — the spike's deliverable is *captured real payloads*, not
   just notes.
5. Repo bootstrap: create public `github.com/joenandez/utah` (MIT), reserve the npm name,
   move these two docs there as the founding documents.

### Phase 1 — SessionStart, end to end, hardened (~2–3 weeks)

The user-mandated proving ground: one event, all nine harnesses, fully validated before anything
else. SessionStart is also the Subspace memory launch vehicle (inject memory context silently at
session boot).

1. Dispatcher CLI (`exec`) wired for SessionStart only; `install`/`uninstall`/`doctor` for all
   adapters (adapter order: Claude → Codex → Devin CLI → Grok [Tier A] → OpenCode → Pi → Prime
   [Tier C] → Hermes [Tier B] → dsh [bridge]).
2. **E2E harness** (in `testkit/`): dockerized runner per harness, headless invocation
   (`claude -p`, `codex exec`, `opencode run`, `pi --mode json`, `prime-agent` headless,
   `dsh` headless, `grok -p`, `hermes` CLI, `devin` CLI), two assertions per harness:
   - *Fired*: sentinel file written by a test hook proves the trampoline ran with a
     Claude-shaped payload (schema-validated).
   - *Injected*: a canary string in `additionalContext` provably reaches the model — asserted by
     asking the (cheapest available) model to echo the canary, or by transcript inspection where
     the harness exposes one. Where injection is degraded (Hermes per-turn, Grok TBD), the test
     asserts the documented degradation instead.
3. Hardening checklist: crash isolation (a throwing user hook never breaks the harness), hook
   timeout budgets under host ceilings, non-TTY execution, large-output spill, concurrent hooks,
   config hot-reload, malformed hooks.json (clear diagnostics, never a broken session), `doctor`
   detecting stale shims after harness upgrades.
4. **Subspace pilot**: Subspace memory's session-start injection running on at least Claude
   Code + Codex + OpenCode via the library in a real workflow.
5. Exit criteria (**all harnesses required — no waivers**): e2e green on all nine harnesses
   (Devin = Devin CLI; cloud Devin's documented API/playbook workaround stands in for it and
   Grok/Hermes may pass via their *documented* degradation assertions, but every harness must
   have a passing, evidence-producing e2e job), coverage ≥90% overall / ≥95% core, docs for
   SessionStart published, `v0.1.0` released. The full goal prompt with verification criteria:
   [goal-prompt.md](./goal-prompt.md).

### Phase 2 — UserPromptSubmit + Stop (~2 weeks)

Turn-level events; first blocking semantics (prompt rejection, forced continuation) and loop
protection. Adds per-turn injection path (which also upgrades Hermes SessionStart parity and
gives Subspace memory *retrieval-per-prompt*). Same e2e bar: fired/injected/blocked assertions
per harness. Release `v0.2.0`.

### Phase 3 — PreToolUse + PostToolUse (~2–3 weeks)

The hardest semantics: matchers against host-specific tool names (a normalization table:
`apply_patch`→`Edit`-class, etc., while always exposing `native_tool_name`), permission
decisions and their merge order, `updatedInput` rewrite, PostToolUse feedback, MCP tool-name
convention (`mcp__server__tool`). E2E adds *blocked* (tool provably didn't run) and *rewritten*
(arg change provably applied) assertions. Release `v0.3.0`.

### Phase 4 — v1.0: spec publication & ecosystem (~2 weeks)

Spec v1.0 published (site + JSON Schema URL), security docs (hooks run arbitrary code: trust
model, per-harness trust flows like Codex's review gate), Windows pass, author SDK polish,
rulesync target contribution, proposal to the Agent Plugins TSC as a component type, and
upstream PRs where they beat local shims (dsh bridge gaps, OpenCode native compat issue #12472).

## 5. Testing strategy (target: ≥90% overall, ≥95% core)

Three layers, all fixture-driven so the sentinel (§6) can regenerate them:

1. **Unit** (fast, hermetic): schema validation, matcher engine (golden table incl. Claude's
   unanchored-regex and `|`/`,` list quirks), config merge/precedence, executor edge cases
   (exit 1 vs 2, stdout `{`-detection, timeout kill, 10k overflow, non-UTF8, crash), result
   merger (`deny > ask > allow`, context concatenation, last-finisher `updatedInput`).
2. **Conformance** (per adapter, no real harness): every adapter run against the shared
   `testkit/` fixture corpus — *captured real payloads* from each harness version (recorded in
   Phase 0/1 spikes, refreshed by the sentinel). Asserts normalize→dispatch→denormalize
   round-trips byte-for-byte against golden outputs. A new harness version = new fixture set;
   diffs are reviewable artifacts.
3. **E2E** (slow lane, real harnesses in Docker): the fired/injected/blocked/rewritten
   assertions per event per harness described in §4. Runs on: PRs touching adapters (affected
   harness only), nightly (full matrix, pinned versions), and weekly sentinel runs
   (latest versions — this is the drift alarm). Model-dependent steps use the cheapest model
   per harness and deterministic prompts; where a harness supports transcript inspection we
   avoid model calls entirely.

Supporting policy: coverage gate in CI (fail <90%); mutation testing (Stryker) on core merge/
matcher logic quarterly; the capability matrix is itself a test (declared vs observed);
every bug found in the wild lands as a fixture first.

## 6. Autonomous maintenance: the sentinel

The library's premise is that the ground under it shifts weekly. We build the maintenance loop
as a first-class part of the repo from Phase 1 (report-only), enforcing from Phase 2.

### 6.1 Watch list

`sentinel/sources.yaml` — per harness: docs URLs (hooks/config pages), changelog/releases feed,
repo, package registry entry (npm/crates/PyPI), pinned "last reviewed" version + content hashes
of doc pages, and the adapter files affected. The research doc's §7 source list seeds this.

### 6.2 Weekly pipeline (scheduled CI + agent runner)

```
snapshot ─▶ diff ─▶ triage ─▶ patch ─▶ validate ─▶ adversarial review ─▶ merge ─▶ release ─▶ report
```

1. **Snapshot & diff**: fetch all watched docs/changelogs/release feeds; diff against stored
   hashes; detect new harness versions in registries.
2. **Triage** (agent): classify each diff — *irrelevant* / *docs-only* / *capability change* /
   *breaking change* — and file a structured issue per actionable item with the evidence quoted.
3. **Patch** (agent, e.g. Claude via Agent SDK): implement on a branch: adapter updates, new
   fixtures captured by running the spike scripts against the new harness version, capability
   matrix updates, changelog entry.
4. **Validate**: full unit + conformance + e2e matrix against both pinned and latest harness
   versions; coverage gate; `doctor` self-check.
5. **Adversarial review** (opposite agent — if Claude authored, Codex reviews via `codex exec`,
   and vice versa): reviewer gets the triage evidence + diff and must independently confirm
   (a) the upstream change is real (re-fetch sources), (b) the patch matches observed behavior
   (re-run the relevant e2e job), (c) no capability regression is silently introduced. Blocking
   findings loop back to patch; the reviewer cannot edit code, only reject with reasons.
6. **Merge & release**: auto-merge requires green CI + adversarial approval + policy gate
   (§6.3). Changesets decides semver: fixture/adapter fixes = patch; capability additions =
   minor; **anything touching spec/ or reducing a declared capability = major and always
   human-gated**. npm publish with provenance; GitHub release notes generated from triage
   issues.
7. **Report**: weekly digest (what changed upstream, what we shipped, what's awaiting a human)
   posted to the repo (and Subspace's channel of choice).

### 6.3 Guardrails

- Human-gated paths: `packages/spec/**`, capability *downgrades*, major bumps, any change to the
  sentinel itself, dependency additions.
- The patch agent has no access to publish tokens; publishing happens only via the CI release
  job after merge.
- Canary window: releases sit in a `next` dist-tag for 48 h of nightly e2e before `latest`
  promotion; auto-rollback (re-tag previous) on nightly failure.
- Kill switch: a repo variable pauses the sentinel; every automated PR is labeled and revertible
  in one commit.
- Budget cap per run (tokens + e2e minutes) with alert-on-exceed rather than silent truncation.

## 7. Subspace integration

- Subspace memory ships a single hook script (`subspace-memory hook`) speaking the Claude
  contract; `.agents/hooks.json` registers it for SessionStart (Phase 1: inject memory context),
  then UserPromptSubmit (retrieval per prompt) and Stop/PostToolUse (capture) in Phases 2–3.
- Subspace's installer just shells out to `utah install` — harness detection, shims, and
  degradation messaging come free.
- Cloud Devin: Subspace uses the documented workaround (Devin API session-create prompt +
  knowledge entries), outside the hooks runtime.

## 8. Risks

| Risk | Mitigation |
|---|---|
| Harness churn breaks adapters silently (dsh is an rc; Codex ships weekly) | The sentinel is the product answer; nightly latest-version e2e is the alarm; capability matrix as executable contract |
| Trust/security gates (Codex hook trust review, Pi/Grok project trust) block silent install | `install` surfaces each harness's trust step explicitly; `doctor` verifies; never bypass trust flows programmatically |
| A harness objects to shim-in-native-config | Shims are clearly marked, additive, uninstallable; prefer upstream contribution where offered (dsh bridge, OpenCode issue #12472) |
| Claude Code adds/changes contract (it's the spec source) | Weekly changelog watch; spec versioning decouples us — we track deliberately, not automatically |
| rulesync or the Agent Plugins TSC absorbs the space | Publish the spec early and contribute it — being the reference implementation is the win either way |
| E2E cost/flakiness across 9 harnesses × API keys | Cheapest models, transcript-inspection over model-echo where possible, pinned-version PR lane vs latest-version weekly lane; all harnesses are release-blocking (locked decision), so flaky jobs get retries + quarantine-with-issue rather than waivers |
| In-process adapters (OpenCode/Pi/Prime) crash the host | Adapters are try/catch-total, spawn user hooks out of process, and fail open (log + continue) unless the user opts into fail-closed |

## 9. Decisions

Locked 2026-08-16:

1. **Name**: **Utah** — Universal **Transferable** Agent Hooks (the "T" expansion is
   provisional-recommended; alternatives considered: Tested, Trusted, Tactical). CLI `utah`,
   npm `@joenandez/utah`.
2. **Repo home**: new public repo under the `joenandez` GitHub profile: `joenandez/utah`.
3. **License**: MIT.
4. **Initial release scope**: **all nine harnesses** — Claude Code, Codex, Pi, Grok Build,
   Hermes, DeepSeek harness (dsh), Devin (CLI), OpenCode, Prime Agent. No waivable tier;
   every harness must have a passing, evidence-producing e2e job (documented degradations
   count as their own assertions, not as skips).

Still open:

5. **Sentinel agent pairing** (proposal: Claude authors / Codex reviews) and where the weekly
   digest goes.
6. Confirm the "T" expansion (Transferable recommended).
