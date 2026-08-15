# Harness Research: Hook Surfaces Across Target Agents

> Research snapshot: 2026-08-15. This document is the factual foundation for the
> [implementation plan](./implementation-plan.md). Every claim here should be re-verified by the
> Phase 0 spike before code depends on it; items marked ⚠️ are known to need verification
> (secondary-sourced or under-documented).

## 1. The big picture

Three findings reshape the project relative to what we assumed going in:

1. **The ecosystem has already converged on Claude Code's hook wire format.** Codex CLI shipped a
   near-clone of the format (same stdin JSON, exit-2-blocks, `hookSpecificOutput`, and it even
   exports `CLAUDE_PLUGIN_ROOT`/`CLAUDE_PLUGIN_DATA` aliases). Devin CLI and Grok Build *read
   `.claude/settings.json` hooks directly*. DeepSeek's harness ships an official
   `@deepseek-ai/dsh-hooks-claude-code` compatibility bridge. Hermes shell hooks accept
   `{"decision":"block"}` / exit-2 semantics. Gemini CLI (not in our target list, but a signal)
   kept the contract and renamed the events. For most targets, our job is **config placement,
   dialect translation, and gap-shimming — not building interception from scratch.**

2. **Agent Plugins 1.0 explicitly excludes hooks.** From the spec: *"Other component types — such
   as commands, hooks, agents, rules, and LSP servers — remain too client-specific for a stable
   portable contract and are outside the v1 format until their formats converge."* There is no
   hooks item on their published roadmap. A clean, neutral hooks spec demonstrating that
   convergence is exactly the missing component type — and Agent Skills (Anthropic format →
   neutral spec at agentskills.io → ~40 products) is the proven playbook for getting it adopted.

3. **Nobody occupies the niche.** The closest projects are security reference monitors (Sondera,
   Clash), a compile-time config generator (rulesync), and claude-mem's private internal
   abstraction (~90k★ memory tool that translates five canonical hook events across several
   agents — proof the abstraction works, never extracted as a library). No one has shipped
   "one hooks.json, N harnesses" as a reusable open-source runtime.

## 2. Source of truth: Claude Code hooks (summary of the normative contract)

Full reference: https://code.claude.com/docs/en/hooks (fetched 2026-08-15). Claude Code now has
**31 hook events** and **5 handler types** (`command`, `http`, `mcp_tool`, `prompt`, `agent`).
The portable subset we standardize on is the five events every serious harness has converged on:
`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`.

Contract essentials (per current docs — these are the exact behaviors our runtime must reproduce):

- **Config shape** (3 nesting levels): `{"hooks": {"<Event>": [{"matcher": "...", "hooks": [{"type": "command", "command": "...", "timeout": 600}]}]}}`.
  Settings merge across user/project/local levels; identical handlers dedupe; live file-watcher reload.
- **Stdin JSON** common fields: `session_id`, `transcript_path`, `cwd`, `hook_event_name`, plus
  per-event fields (`tool_name`/`tool_input`/`tool_use_id`/`tool_response`, `prompt`, `source`,
  `stop_hook_active`, `last_assistant_message`, ...). `permission_mode`, `prompt_id`, `effort`
  where applicable.
- **Exit codes**: `0` = success (stdout parsed as JSON iff it starts with `{`; plain stdout enters
  model context **only** for `SessionStart`/`UserPromptSubmit`/`UserPromptExpansion`); `2` =
  blocking error on blockable events (stderr becomes the reason); **any other code (incl. 1)
  never blocks** — non-blocking error. Exit 0 never *approves* (normal permission flow still applies).
- **JSON stdout** universal fields: `continue`, `stopReason`, `systemMessage` (user-facing,
  not model-facing), `suppressOutput` (accepted, no-op). Per event:
  - `SessionStart`: `hookSpecificOutput.additionalContext` (silent context injection),
    `initialUserMessage`, `sessionTitle`, `watchPaths`, `reloadSkills`; plain stdout also injects.
  - `UserPromptSubmit`: `decision: "block"` + `reason`, `suppressOriginalPrompt`, and
    `hookSpecificOutput.additionalContext` (**must be nested — top-level silently ignored**).
  - `PreToolUse`: `hookSpecificOutput.permissionDecision` ∈ `allow|deny|ask|defer` +
    `permissionDecisionReason`, `updatedInput` (replaces the **entire** input object),
    `additionalContext`. Merge across parallel hooks: most restrictive wins (`deny > defer > ask > allow`).
  - `PostToolUse`: `decision: "block"` + `reason` (feedback to model; tool already ran),
    `additionalContext`, `updatedToolOutput`.
  - `Stop`: `decision: "block"` + `reason` (forces continuation with reason as next instruction);
    `stop_hook_active` input + 8-consecutive-block cap prevents infinite loops.
- **Matchers**: exact-string / `|`-and-`,`-separated lists for alphanumeric patterns; anything else
  is **unanchored JS regex** (`Edit.*` matches `NotebookEdit`). Tool events match `tool_name`
  (MCP tools: `mcp__<server>__<tool>`); `SessionStart` matches `source`
  (`startup|resume|clear|compact|fork`). `UserPromptSubmit` and `Stop` have **no matcher support**.
- **Execution**: all matching hooks run in parallel to completion, results merge; default timeout
  **600 s** (not 60); output strings capped at 10,000 chars (overflow spilled to file); hooks run
  with no controlling terminal; env: `CLAUDE_PROJECT_DIR`, `CLAUDE_CODE_SESSION_ID`, etc.
- **Adapter-relevant gotchas** (verified against the docs): exit 1 never blocks; `suppressOutput`
  is a no-op; stdout must start with `{` to be JSON-parsed (shell profile echo breaks it);
  Windows paths arrive with backslashes; PostToolUse `tool_response` (structured object) differs
  from PostToolBatch's serialized form; a timed-out command hook does **not** block.

## 3. Per-harness findings

### Tier A — native Claude-dialect hooks (config placement + dialect deltas only)

#### Claude Code (source of truth)
- Config: `~/.claude/settings.json`, `.claude/settings.json`, `.claude/settings.local.json`,
  plugin `hooks/hooks.json`, skill/agent frontmatter. Everything in §2 applies natively.

#### OpenAI Codex CLI
- Repo: github.com/openai/codex (Rust). Docs: learn.chatgpt.com/docs/hooks.
- Full Claude-style hooks system, stable since ~v0.124 (April 2026), gated by `features.hooks`.
- Registration: `~/.codex/hooks.json`, project `.codex/hooks.json` (**trusted projects only**),
  inline `[hooks]` tables in `config.toml`, plugin `hooks/hooks.json`.
- Events: `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `PreToolUse`, `PermissionRequest`,
  `PostToolUse`, `PreCompact`, `PostCompact`, `Stop`, `SubagentStart`, `SubagentStop`.
- Same stdin common fields + `model`, `turn_id`; same exit-code semantics; same
  `hookSpecificOutput` shapes; `async: true` background hooks; default timeout 600 s;
  output >~2,500 tokens spilled to temp files (`additionalContextLimit` per hook).
- Deltas vs Claude: `commandWindows` field; hook **trust review** required for non-managed hooks
  (`/hooks` TUI, `--dangerously-bypass-hook-trust`); tool names differ (`apply_patch` alongside
  `Bash`/`Edit`/`Write`). ⚠️ Conflicting reports on whether `permissionDecision` supports
  `allow`/`ask` or `deny` only — Phase 0 spike must verify against the shipped binary.
- Also relevant: `codex exec` non-interactive mode with JSON event stream; `codex app-server`
  (JSON-RPC over stdio with approval callbacks) as a deeper future integration surface;
  session rollout JSONL at `$CODEX_HOME/sessions/`.

#### Devin CLI ("Devin for Terminal")
- Docs: docs.devin.ai/cli/extensibility/hooks/overview.
- Hooks in project `.devin/hooks.v1.json` or `"hooks"` key in `.devin/config.json`(.local),
  user `~/.config/devin/config.json`. **Reads Claude Code hooks directly** from
  `.claude/settings.json`, `.claude/settings.local.json`, `~/.claude/settings.json`
  (disable via `read_config_from.claude`). Docs state hooks "are compatible with Claude Code hook format."
- Events (8): `PreToolUse`, `PostToolUse`, `PermissionRequest`, `UserPromptSubmit`, `Stop`,
  `PostCompaction` (note: not `PreCompact`/`PostCompact`), `SessionStart`, `SessionEnd`.
- Adds a unique `type: "prompt"` hook (LLM-evaluated decision). Env: `DEVIN_PROJECT_DIR`.
- Output: exit 2 blocks; `{"decision": "approve"|"block", "reason"}`;
  `hookSpecificOutput.additionalContext`; `hookSpecificOutput.updatedInput` on PreToolUse.

#### Cloud Devin (devin.ai web/Slack/API) — **no hook surface**
- No local lifecycle interception exists. Extensibility is coarse: API v3 (sessions, knowledge,
  playbooks, automations), playbooks (template prompts), knowledge (auto-included notes),
  YAML environment blueprints (session-boot setup), managed MCP connectors.
- Our support target is **Devin CLI**; for cloud Devin the memory use case degrades to
  API-level session-create prompt injection + knowledge entries. Documented as out of scope
  for the hooks runtime itself.

#### Grok Build (xAI `grok`)
- Docs: docs.x.ai/build/features/hooks. Repo: github.com/xai-org/grok-build (Rust). Beta since
  May 2026. (Not to be confused with the third-party `superagent-ai/grok-cli`.)
- Hooks: JSON files in `~/.grok/hooks/*.json` and `<project>/.grok/hooks/*.json`; **also reads
  Claude Code `.claude/settings.json` and Cursor `.cursor/hooks.json` formats natively.**
- Events: `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`,
  `PostToolUseFailure`, `PermissionDenied`, `Stop`, `StopFailure`, `Notification`,
  `SubagentStart`, `SubagentStop`, `PreCompact`, `PostCompact`.
- Deltas: **only `PreToolUse` can block** (`{"decision":"deny","reason"}` or exit 2); everything
  else fails open. Stdin payload uses camelCase keys (`hookEventName`, `sessionId`, `toolName`,
  `toolInput`) ⚠️ — verify exact casing in the spike. Default timeout **5 s** (vs Claude's 600 s).
  Env vars `GROK_HOOK_EVENT/NAME/SESSION_ID/WORKSPACE_ROOT`. `type: "http"` supported.
  ⚠️ SessionStart context-injection semantics under-documented — verify whether stdout/
  `additionalContext` reaches model context. Trust store `~/.grok/trusted_folders.toml`;
  `grok inspect` shows loaded hooks.

### Tier B — shell-hook protocol, different event vocabulary

#### Hermes (Nous Research `hermes-agent`)
- Repo: github.com/NousResearch/hermes-agent (Python). Docs: hermes-agent.nousresearch.com/docs.
- Four hook systems; the relevant one for us is **shell hooks**: `hooks:` block in
  `~/.hermes/config.yaml` pointing at scripts (any language). JSON on stdin
  (`hook_event_name`, `tool_name`, `tool_input`, `session_id`, `cwd`, `extra`); JSON stdout.
  **Explicitly Claude Code–compatible outputs**: `{"decision":"block","reason"}`, exit 2 blocks,
  `matcher` regex, timeout ≤300 s, plus `fail_closed: true` (fails closed on hook error — a
  capability Claude itself lacks).
- Event vocabulary is its own: `pre_tool_call` (block/approve directive), `post_tool_call`,
  `transform_tool_result`, `pre_llm_call` (**inject context — the UserPromptSubmit analog**;
  `{"context": "..."}` injects), `post_llm_call`, `pre_verify` (block at completion gate — the
  Stop analog), `on_session_start` (observer-only — **no injection at session start**;
  injection happens per-turn via `pre_llm_call` or via system-prompt sections/context files).
- No project-level config file; global `~/.hermes/config.yaml` only. Reads AGENTS.md/CLAUDE.md
  chains. `hermes import-agent claude-code` migrates Claude config.
- Python plugins (`~/.hermes/plugins/`) offer richer directive hooks (~40 events) if the shell
  surface proves insufficient.

### Tier C — in-process plugin/extension bridge (we ship a small native-language shim)

#### OpenCode (sst/opencode)
- Docs: opencode.ai/docs/plugins. Extensibility = in-process JS/TS plugins; **no native shell-hook
  protocol** (only a legacy `experimental.hook` shim for `file_edited`/`session_completed`).
- Plugins load from project `.opencode/plugins/` and `~/.config/opencode/plugins/`, or npm via
  `"plugin": [...]` in `opencode.json`.
- Hook interface (from `@opencode-ai/plugin`): `config` (startup), bus `event` stream
  (`session.created`, `session.idle`, `session.compacted`, `permission.asked`, ...),
  `chat.message` (mutate parts — prompt interception/injection), `chat.params`,
  `permission.ask` (allow/deny/ask via `output.status`), `tool.execute.before` (mutate
  `output.args`; **throw to block**), `tool.execute.after` (mutate output),
  `experimental.chat.system.transform`, `experimental.session.compacting`.
- Event mapping for our adapter: `config`/`session.created` → SessionStart; `chat.message` →
  UserPromptSubmit; `tool.execute.before` → PreToolUse (block via throw; arg rewrite native);
  `tool.execute.after` → PostToolUse; `session.idle` → Stop (⚠️ force-continue semantics need a
  spike — likely via `client.session.prompt`).
- Prior art to vendor/study: **magarcia/opencode-claude-hooks** (MIT, tiny, ~80% mapping done)
  and its event-mapping table; native Claude-hooks compat requested upstream (issue #12472).

#### Pi (badlogic/pi-mono → Earendil Works)
- Repo: github.com/badlogic/pi-mono; npm `@earendil-works/pi-coding-agent`; docs pi.dev.
- Extensions: TypeScript modules in `~/.pi/agent/extensions/*.ts` (global), `.pi/extensions/*.ts`
  (project), loaded via jiti; hot-reload `/reload`; project trust gate.
- Events (rich, in-process): `session_start` (reason: startup/reload/new/resume/fork),
  `before_agent_start` (inject message + rewrite system prompt), `input` (intercept/transform
  user input), `tool_call` (**return `{block: true, reason}`; `event.input` mutable**),
  `tool_result` (modify), `context` (edit message array pre-LLM-call), `agent_end`,
  `agent_settled` (true "stopped and nothing queued" signal), `session_shutdown`, provider
  request/response hooks, and more.
- No first-party MCP client (extensions register tools instead). No shell-hook protocol — our
  adapter is a pi extension that spawns command hooks with the Claude stdin contract.

#### Prime Agent (Prime Intellect)
- Repo: github.com/PrimeIntellect-ai/prime-agent. **Hard fork of pi-mono** — inherits pi's
  extension system verbatim (`ExtensionAPI` still imported from `@earendil-works/pi-coding-agent`).
- Config: `~/.prime/agent/settings.json`, project `.prime/agent/settings.json`; extensions in
  `~/.prime/agent/extensions/` and `.prime/agent/extensions/`.
- Same event set as Pi ⇒ **one shared extension codebase, two install targets.** Watch for drift
  as the fork diverges (it already replaced the tool surface with an IPython kernel).
- MCP is wrapped as kernel-side Python skills, not agent tools — irrelevant to our hook path.

#### DeepSeek Harness (`dsh`)
- Repo: github.com/deepseek-ai/deepseek-harness (TypeScript, MIT, released 2026-08-13,
  v0.1.0-rc **developer preview — breaking changes promised**). Built on the Cordis plugin kernel.
- Native extension points: `agent/session-start`, `agent/pre-step` (rewrite/reject messages),
  `tools/pre-execute` (deny/ask), `tools/post-execute` (transform), `agent/turn-stopping`
  (Stop analog; can `steer()` another step), `agent.inject()` for context injection.
- **Ships `@deepseek-ai/dsh-hooks-claude-code`**: official bridge running Claude Code
  `hooks.json` command hooks on those native points. Mapped: SessionStart, UserPromptSubmit,
  PreToolUse (deny/ask honored; **`allow`/`updatedInput` NOT honored**), PostToolUse, Stop,
  SubagentStart/Stop. Exit-2 and most-restrictive merge implemented; command hooks only;
  single process-level configPath; 10-min default timeout.
- Our adapter: point the bridge's configPath at our compiled hooks file (or contribute upstream
  patches for the gaps). Highest-churn target on the list — weekly watch is essential.

## 4. Capability matrix (five priority events × nine harnesses)

Legend: ✅ full parity with Claude semantics · 🟡 partial/degraded (see note) · ❌ unavailable ·
⚠️ needs Phase 0 verification

| Harness | SessionStart (silent inject) | UserPromptSubmit (inject/block) | PreToolUse (block/rewrite) | PostToolUse (feedback/inject) | Stop (force-continue) | Integration mechanism |
|---|---|---|---|---|---|---|
| Claude Code | ✅ | ✅ | ✅ | ✅ | ✅ | native (source of truth) |
| Codex CLI | ✅ | ✅ | ✅ ⚠️ (`allow`/`ask` support unconfirmed) | ✅ | ✅ | native dialect (`.codex/hooks.json`) |
| Devin CLI | ✅ | ✅ | ✅ (incl. `updatedInput`) | ✅ | ✅ | native; reads `.claude/settings.json` |
| Grok Build | 🟡 ⚠️ (injection semantics undocumented) | 🟡 (no block — fails open) | ✅ (deny only; no `ask`/`updatedInput` ⚠️) | 🟡 (observe only) | 🟡 (observe only) | native dialect (`.grok/hooks/`); reads `.claude/settings.json` |
| Hermes | 🟡 (inject per-turn via `pre_llm_call`, not at session boot) | ✅ (`pre_llm_call` inject + block) | ✅ (+ fail-closed option) | ✅ (`post_tool_call`/`transform_tool_result`) | ✅ (`pre_verify` gate) | shell hooks, event-name mapping |
| DeepSeek dsh | ✅ (via official CC bridge) | ✅ | 🟡 (deny/ask; no `allow`/`updatedInput`) | ✅ | ✅ | official Claude-hooks bridge plugin |
| Devin (cloud) | 🟡 (API/playbook/knowledge only) | ❌ | ❌ | ❌ | ❌ | out of scope for runtime; documented workaround |
| OpenCode | ✅ (plugin) | ✅ (`chat.message` parts) | ✅ (throw-to-block; native arg rewrite) | ✅ | 🟡 ⚠️ (`session.idle`; continue semantics TBD) | our TS plugin |
| Pi | ✅ (extension) | ✅ (`input`/`before_agent_start`) | ✅ (`tool_call` block+mutate) | ✅ (`tool_result`) | ✅ ⚠️ (`agent_settled` + queued message) | our TS extension |
| Prime Agent | ✅ | ✅ | ✅ | ✅ | ✅ ⚠️ | same TS extension as Pi |

## 5. Prior art: leverage / fork / study decisions

| Project | What it is | Verdict |
|---|---|---|
| [agent-plugins-spec](https://github.com/agentplugins/agent-plugins-spec) | Agent Plugins 1.0 (Amazon/Cursor/Microsoft/OpenAI/Vercel TSC, 2026-08-06). Hooks explicitly excluded "until formats converge" | **Align with**: ship hooks.json as a plugin-embeddable dir; propose as v1.1 component type |
| [claude-mem](https://github.com/thedotmack/claude-mem) (~90k★, Apache-2.0) | Cross-agent memory via private 5-event lifecycle-hook abstraction (Claude/OpenCode/Gemini/Codex/Copilot installs) | **Study**: proof of concept for exactly our abstraction + install UX (`install --ide X`); not reusable as a library |
| [Sondera](https://github.com/sondera-ai/sondera-coding-agent-hooks) (222★, MIT, Rust) | Security reference monitor: per-agent hook binaries → gRPC daemon → Cedar policies; publishes per-agent enforcement matrix | **Study**: best ground truth for per-agent capability matrices; too daemon/security-centric to fork |
| [coding-agent-hooks crate](https://lib.rs/crates/coding-agent-hooks) (Apache-2.0, pre-1.0) | Rust normalization layer (`HookProtocol`, typed hook inputs) from the Clash project | Fork candidate **only if** we chose Rust; we choose TS (see plan §3) |
| [opencode-claude-hooks](https://github.com/magarcia/opencode-claude-hooks) (MIT, tiny) | OpenCode TS plugin executing Claude hook configs, ~80% mapping | **Vendor/fork** as the starting point for our OpenCode adapter; harden + upstream credit |
| [rulesync](https://github.com/dyoshikawa/rulesync) (1.3k★, MIT, very active) | Compile-time config sync across ~25 tools incl. a hooks matrix | **Study + distribution channel**: publish our spec as a rulesync target later; don't fork (8 unrelated feature types) |
| [cchooks](https://github.com/GowayLee/cchooks) (131★, MIT, Python) / claude-hooks-sdk (npm) | Typed hook-author SDKs wrapping Claude's stdin/stdout contract | **Pattern source** for our author-facing typed SDK |
| [1Password/agent-hooks](https://github.com/1Password/agent-hooks) (67★, MIT) | One hook shipped to 4 agents via hand-rolled per-agent adapters | **Study**: evidence of demand; adapter/install structure |
| ACP ([agentclientprotocol](https://github.com/agentclientprotocol/agent-client-protocol), 2.3k★) | Editor↔agent protocol with `session/request_permission` | Future integration vector (agents running under ACP clients); wrong primary mechanism |
| MCP-as-interception / LLM-gateway proxies / PTY wrappers | Alternative interception vectors | **Rejected as primary**: MCP misses built-in tools; proxies lack structured lifecycle events and break vendor auth; PTY is brittle. MCP remains a companion surface for memory retrieval |
| [AgentHook](https://github.com/agentic-thinking/agenthook) (2★) | Audit-envelope "hooks" spec (governance telemetry) | Name-collision awareness only |

## 6. Known unknowns for the Phase 0 verification spike

1. Codex `permissionDecision`: does the shipped binary honor `allow`/`ask`/`updatedInput`, or deny-only?
2. Grok Build: exact stdin key casing; whether SessionStart stdout/`additionalContext` reaches model
   context; behavior of its 5 s default timeout under our dispatcher.
3. OpenCode: reliable Stop force-continue path from a plugin (`session.idle` + `client.session.prompt`?).
4. Pi/Prime: force-continue after `agent_settled` (queue a follow-up message?); extension crash isolation.
5. dsh: bridge configPath override mechanics; rc-version churn (re-verify weekly).
6. Devin CLI: precedence when both `.devin/hooks.v1.json` and `.claude/settings.json` define hooks;
   exact `PostCompaction` payload.
7. Hermes: whether shell hooks run in CLI mode (not just gateway); `pre_llm_call` context-injection
   size limits.
8. Claude Code: confirm hooks.json-in-plugin behavior for our distribution path; managed-settings
   interactions (`allowManagedHooksOnly`, `disableAllHooks`).

## 7. Sources

Claude Code: [hooks reference](https://code.claude.com/docs/en/hooks) · [hooks guide](https://code.claude.com/docs/en/hooks-guide) · [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)

Codex: [hooks docs](https://learn.chatgpt.com/docs/hooks) · [config reference](https://learn.chatgpt.com/docs/config-file/config-reference) · [openai/codex config.md](https://github.com/openai/codex/blob/main/docs/config.md) · [app-server README](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md) · [hooks PR #19905](https://github.com/openai/codex/pull/19905)

OpenCode: [plugins](https://opencode.ai/docs/plugins/) · [config](https://opencode.ai/docs/config/) · [plugin types source](https://raw.githubusercontent.com/sst/opencode/dev/packages/plugin/src/index.ts)

Devin: [CLI hooks overview](https://docs.devin.ai/cli/extensibility/hooks/overview) · [lifecycle hooks](https://docs.devin.ai/cli/extensibility/hooks/lifecycle-hooks) · [config file](https://docs.devin.ai/cli/reference/configuration/config-file) · [API overview](https://docs.devin.ai/api-reference/overview) · [llms.txt index](https://docs.devin.ai/llms.txt)

Grok Build: [overview](https://docs.x.ai/build/overview) · [hooks](https://docs.x.ai/build/features/hooks) · [settings](https://docs.x.ai/build/settings) · [announcement](https://x.ai/news/grok-build-cli) · [xai-org/grok-build](https://github.com/xai-org/grok-build)

Hermes: [repo](https://github.com/NousResearch/hermes-agent) · [docs](https://hermes-agent.nousresearch.com/docs/) (hooks.md, mcp.md, context-files.md)

DeepSeek: [deepseek-harness repo](https://github.com/deepseek-ai/deepseek-harness) (docs/architecture.md, extension-cookbook.md, packages/hooks/hooks-claude-code)

Pi / Prime: [pi-mono](https://github.com/badlogic/pi-mono) · [extensions.md](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/extensions.md) · [pi.dev](https://pi.dev) · [prime-agent](https://github.com/PrimeIntellect-ai/prime-agent) · [Prime Agent blog](https://www.primeintellect.ai/blog/prime-agent)

Ecosystem: [Agent Plugins spec 1.0.0](https://github.com/agentplugins/agent-plugins-spec/blob/main/spec/1.0.0.md) · [agent-plugins.org](https://agent-plugins.org/specification) · [Gemini CLI hooks](https://geminicli.com/docs/hooks/reference/) · [Speakeasy hooks survey](https://www.speakeasy.com/resources/ai-agent-hooks/) · [agentskills.io](https://agentskills.io) · plus per-project links in §5.
