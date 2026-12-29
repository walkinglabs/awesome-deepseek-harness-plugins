# Awesome DeepSeek Harness Plugins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

English | [简体中文](README.zh.md)

> A curated index of plugins, starters, tools, and primary resources for [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/deepseek-harness).

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) is DeepSeek AI's open-source, plugin-first agent harness: models, tools, skills, sessions, sandboxes, filesystems, loops, orchestration, and UI can all be composed as plugins.

> **Developer preview** — DSH is changing quickly and may introduce breaking changes. This independent community list is not endorsed by DeepSeek AI or walkinglabs. Review source code and pin a DSH version/commit before installing any third-party plugin. [中文说明](README.zh.md)

```mermaid
flowchart LR
  User["Developer / User"] --> Web["DSH Web UI or CLI"]
  Web --> Runtime["DeepSeek Harness runtime"]
  Runtime --> Agent["Agent loop"]
  Agent --> Model["Model provider"]
  Agent --> Tools["Tools & skills"]
  Runtime -. loads .-> Plugins["Plugins"]
  Plugins --> Tools
  Plugins --> UI["Web UI extensions"]
  Plugins --> State["Sessions, settings & services"]

  classDef core fill:#0b65c2,color:#fff,stroke:#084c94;
  classDef plugin fill:#e6f4ff,color:#083b66,stroke:#4fa3e3;
  class Runtime,Agent core;
  class Plugins,UI,State plugin;
```

## Quick Tutorial — Install DSH and Write Your First Plugin

### 1. Install and run DeepSeek Harness

Install a current [Node.js](https://nodejs.org/) release, then run:

```sh
npx @deepseek-ai/dsh web
```

Open `http://127.0.0.1:3080`. In **Settings → Models**, add a DeepSeek API key; then select a workspace before starting a session. The official [Web UI guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/index.md) explains the next steps.

### 2. Create a minimal plugin from source

Plugin development currently starts from an official DSH checkout:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
mkdir -p scratch-plugin/src
```

Create `scratch-plugin/src/hello-plugin.ts`:

```ts
import type { Context } from '@deepseek-ai/cordis'

export const name = 'hello-plugin'

export function apply(ctx: Context) {
  console.log('[hello-plugin] loaded')
}
```

Then create `scratch-plugin/cordis.yml`. Replace the path with the absolute path printed by `pwd` in the DSH checkout:

```yaml
- insert:
    - id: hello
      name: '/absolute/path/to/deepseek-harness/scratch-plugin/src/hello-plugin.ts'
```

Run the development overlay:

```sh
pnpm dsh web --patch ./scratch-plugin/cordis.yml
```

When DSH starts, the terminal should show `[hello-plugin] loaded`. This is the smallest valid DSH plugin: export `apply(ctx)` and register capabilities through the Cordis context. To add an agent-callable tool, declare `export const inject = ['tools']` and register it with the documented DSH tool API. Follow the official [first plugin](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/index.md) and [tool-plugin](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/tool.md) tutorials for the complete, current API.

### 3. How the plugin mechanism works

```mermaid
flowchart TD
  Overlay["cordis.yml overlay"] -->|loads| Module["Plugin module"]
  Module --> Contract["name · inject · apply(ctx, config)"]
  Contract --> Inject["inject: wait for required services"]
  Contract --> Config["Config schema: validate settings and defaults"]
  Contract --> Apply["apply: register capabilities"]
  Apply --> Capabilities["Tools · commands · events · UI · services"]
  Capabilities --> Runtime["Cordis / DSH runtime"]
  Runtime --> Effects["Lifecycle-managed effects"]
  Effects --> Cleanup["Unload or HMR: registrations are cleaned up"]
```

DSH is built on **Cordis**, a runtime composition framework. A plugin is not merely an npm dependency: it is a module that DSH loads into a live context. The plugin declares a `name`, optionally declares `inject` dependencies such as `['tools']`, and exports `apply(ctx, config)`. Cordis waits until injected services are ready, validates any exported `Config` schema and defaults, then invokes `apply`.

Inside `apply`, the plugin can register a tool for the agent, a human command, a settings schema, event listeners, Web UI components, or a service for other plugins. Registrations are lifecycle-managed effects: on unload or hot replacement after a config edit, Cordis removes old registrations automatically. Use `ctx.effect()` only when your plugin owns a resource needing explicit cleanup, such as a timer or network connection. See the official [configuration guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/config.md), [service guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/framework/service.md), and [capability seams](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md).

### 4. What this awesome list includes

```mermaid
flowchart TB
  Discover["GitHub discovery\n(recent public candidates)"] --> Verify["Source-level DSH verification"]
  Verify -->|"Manifest/package + documented DSH seam"| Plugin["Verified DSH plugin"]
  Verify -->|"Explicit, inspectable DSH integration"| Resource["Client, launcher, example, or dev resource"]
  Verify -->|"Topic/name/claim only"| Exclude["Excluded\n(not a DSH plugin)"]
  Plugin --> List["Plugin categories in this list"]
  Resource --> List
  List --> Daily["Daily review\nOnly real changes are committed"]
```

The list distinguishes verified DSH plugins from useful but non-plugin resources such as launchers, clients, and ecosystem directories. See the full [inclusion policy](docs/INCLUSION_POLICY.md) for the evidence required before a new entry is added.

### 5. One runtime, different compositions

DSH profiles are plugin compositions rather than separately maintained products. The official base bundle includes model adapters, tools, persistence, sandbox and approval policy, settings, credentials, and telemetry; Web and headless bundles add different entry surfaces. An agent preset can then give a session a different capability set.

```mermaid
flowchart TB
  Base["dsh-base\nmodels · tools · persistence · sandbox\napproval · settings · telemetry"]
  Base --> WebProfile["Web profile\nbrowser application"]
  Base --> HeadlessProfile["Headless profile\none-shot runner"]
  Base --> Preset["Agent preset\nper-session capability composition"]
  Preset --> Loop["Agent loop"]
  Preset --> Toolset["Toolset"]
  Preset --> Providers["LLM / filesystem / subagent providers"]
  Preset --> Policy["Permission & sandbox policy"]
```

This makes a “mode” primarily a selected plugin graph and policy set. It does not guarantee that every composition is stable or suitable for every task; DSH is still a developer preview.

### 6. Tool calls use one guarded execution pipeline

```mermaid
flowchart LR
  Call["Model emits tool call"] --> LoggedCall["Log tool/call"]
  LoggedCall --> Pre["tools/pre-execute\nhooks · permission · sandbox"]
  Pre --> Ask{"Approval needed?"}
  Ask -->|approved| Guards["Monotonic guards"]
  Ask -->|denied / unavailable| Denied["Skip tool body"]
  Guards --> Execute["tools/execute\ntimeout · retry · metrics"]
  Execute --> Body["Tool execute()"]
  Body --> Post["tools/post-execute\naccept · block · replace"]
  Denied --> Post
  Post --> Result["Finalize & log tool/result"]
  Result --> UI["UI result card"]
  Result --> Next["Next model request"]
```

Plugins can insert policy, observability, timeout, or result-handling behavior at documented stages without editing the Agent Loop. The official pipeline also routes Code Mode's dispatched sub-calls through this same path, preserving the approval, sandbox, and logging boundaries.

### 7. Agent turns, steps, and the append-only session log

```mermaid
sequenceDiagram
  participant U as User
  participant A as Agent loop
  participant P as Prompt assembler
  participant M as Model
  participant T as Tool pipeline
  participant L as Append-only session log
  U->>A: followup(message)
  A->>L: turn/start + user/message
  A->>P: assemble prompt sections + tool schemas
  P->>M: request
  M-->>L: assistant/chunk*
  M-->>L: assistant/message
  M->>T: tool/call*
  T-->>L: tool/result*
  A->>L: step/end
  alt more input or tool results are owed
    A->>P: next step
  else no pending work
    A->>L: turn/end
  end
```

The session log is the model-context source of truth: durable events record turns, messages, tool calls/results, and raw stream chunks. Forking, resuming, replay, transcripts, telemetry, and persistence derive from that stream; model-visible content must be reconstructable from it.

### 8. Multi-agent and workflow extension points

```mermaid
flowchart TB
  Parent["Parent agent\nplans, delegates, aggregates"] --> Subagent["Subagent capability seam"]
  Subagent --> Fresh["Fresh child agent"]
  Subagent --> Fork["Forked / continued session"]
  Subagent --> External["External product provider\n(e.g. ACP-backed)"]
  Parent --> Workflow["Workflow capability"]
  Workflow --> Parallel["Parallel branches"]
  Workflow --> Pipeline["Pipeline stages"]
  Workflow --> Background["Background work"]
  Fresh --> Events["subagent/* + session/event"]
  Fork --> Events
  External --> Events
  Workflow --> Events
  Events["Durable session events + live agent events"] --> Inspect["UI, trajectory, replay, telemetry"]
```

DSH provides a hierarchy-oriented delegation surface and workflow components; providers behind the subagent seam can vary. The key architectural point is replaceability and shared observability, not a claim that DSH has invented a new multi-agent paradigm.

## Contents

- [Start Here — Official DSH Resources](#start-here--official-dsh-resources)
- [Install and Discover Plugins](#install-and-discover-plugins)
- [Productivity & Agent Workflow](#productivity--agent-workflow)
- [Context, Memory & Observability](#context-memory--observability)
- [Tools, Integrations & Automation](#tools-integrations--automation)
- [Design & Creative Tools](#design--creative-tools)
- [Browser, Computer Use & Remote Execution](#browser-computer-use--remote-execution)
- [Interfaces & Web UI](#interfaces--web-ui)
- [Developer Tooling](#developer-tooling)
- [Utilities](#utilities)
- [Creative & Personal](#creative--personal)
- [Games & Play](#games--play)
- [Launchers & Clients](#launchers--clients)
- [Ecosystem Indexes](#ecosystem-indexes)
- [Contributing](#contributing)
- [License](#license)

## Start Here — Official DSH Resources

- [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) - Official source repository; the primary reference for releases, issues, and compatibility.
- [Documentation guide](https://deepseek-harness.github.io/deepseek-harness/guide) - Official documentation portal supplied by the DSH project.
- [Run DSH](https://github.com/deepseek-ai/deepseek-harness#run) - Start the local Web UI with `npx @deepseek-ai/dsh web`.
- [Architecture](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md) - How the plugin-first DSH runtime is structured.
- [Capability seams](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/capability-seams.md) - Extension boundaries for DSH capabilities.
- [Cordis primer](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/cordis-primer.md) - Introduction to the underlying composability framework.
- [Development guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/development.md) - Build DSH from source and contribute upstream.
- [Defensive patterns](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/defensive-patterns.md) - Official guidance for safer extensions.
- [Testing](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/testing.md) - DSH testing approaches.
- [Examples](https://github.com/deepseek-ai/deepseek-harness/tree/master/examples) - Official headless, JSON-RPC, MCP-memory, scheduled-web, and Cordis examples.
- [DeepSeek Harness Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions) - Official feedback and community forum.
- [DeepSeek Harness Discord](https://discord.gg/UZ7VEPkDUn) - Community chat linked by the official repository.

## Install and Discover Plugins
- [wwewtech/numes-deepseek-harness](https://github.com/wwewtech/numes-deepseek-harness) - Free Numes models in DeepSeek Harness: zero-dependency local proxy with a hard `$0` route (`:free` + `max_price` guards), never-give-up retries (5s to 5m), auto-discovery, and paid-model protection. Note: the bundle patch replaces the existing `llm-pi-ai` config rather than merging provider entries; users with custom providers should back up `cordis.patch.yml` before installation.

- [dsh-plugin-index](https://github.com/ymck-x/dsh-plugin-index) - In-DSH plugin index that trusts only the `dsh.bundle.patch` field in `package.json`: 10,000+ verified third-party plugins, one-click install, plus a companion website. Verified against the DSH developer preview (2026-10).
- [GitHub topic: `dsh-plugin`](https://github.com/topics/dsh-plugin) - The official recommended GitHub topic for DSH plugin repositories.
- [Plugin registry](https://github.com/vlln/plugin-registry) - A lightweight repository-plugin console and `make-dsh-plugin` development guide.
- [Plugin workshop](https://github.com/omdsh-dev/dsh-hub-workshop) - Community plugin-marketplace and registry workshop.

### Curation policy

The `dsh-plugin` topic, a `dsh-` repository name, or a README claim alone is **not enough** for an entry in this list. Every new plugin must meet the source-level verification policy in [INCLUSION_POLICY.md](docs/INCLUSION_POLICY.md): a real DSH plugin manifest/package or a verifiable, official DSH extension seam. Discovery runs daily over projects from the previous 48 hours; candidates also undergo static security triage of scripts, dependencies, entrypoints, workflows, and sensitive operations. Only candidates that pass both checks are added. This is not a complete security audit or a compatibility guarantee.

## Productivity & Agent Workflow

- [AgentCompare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/tree/c3dc500ac8d45afca5263160b28b545220a0e384) - Compare two to four answers, files, or interactive pages in a DSH Desktop or Web session, with blind or open comparison and review before adoption. v3.3.0 declares DSH `>=0.2.1-rc.3 <0.3.0-0`; model runs can incur charges, and sandbox coverage is limited on Windows.
- [dsh-autocompose](https://github.com/Han-1413141/dsh-autocompose) - Find and compose DSH plugins from a task description, then open an independent chat environment or install the plan into the current profile. Compatible with DSH 0.2.0-rc.2.
- [dsh-file-claim](https://github.com/Nwflower/dsh-file-claim) - File claim/release protection for parallel DSH sessions in one workspace, with stale-heartbeat takeover and a pending three-way-merge area.
- [dsh-worktree](https://github.com/FlashingChen/dsh-worktree) - Permanent Codex-style Git worktrees, agent tools, `/worktree`, and per-repository manifests.
- [dsh-at-file](https://github.com/FSMargoo/dsh-at-file) - Codex-style `@file` mentions that search a workspace and attach file contents to prompts.
- [dsh-open-in-vscode](https://github.com/omdsh-dev/dsh-open-in-vscode) - Open a DSH workspace directly in VS Code from the Web UI.
- [dsh-plannotator](https://github.com/titanwings/dsh-plannotator) - Anchored plan annotations and structured agent feedback.

- [dsh-product-subagent-console](https://github.com/Jokasa7/dsh-product-subagent-console) - Conversation-level multi-agent workbench for editable task planning, real child-session observation, plan-versus-runtime comparison, and evidence-backed recovery previews; tested with DSH 0.1.1-rc.2.
- [dsh-crew](https://github.com/ZSeven-W/dsh-crew) - Dispatch DSH workers from Claude Code or Codex with in-host sessions, live progress, workspace locks, and recursion guards; external CLI workers are an explicit opt-in and use their documented always-approve modes.
- [dsh-daily-progress](https://github.com/omdsh-dev/dsh-daily-progress) - Daily-progress workflow plugin.
- [dsh-revive](https://github.com/omdsh-dev/dsh-revive) - Resume interrupted sessions with a command, tool, and browser control.
- [dsh-book2skill](https://github.com/omdsh-dev/dsh-book2skill) - Five-stage book-to-skill workflow with human approval gates.
- [dsh-loop](https://github.com/vlln/dsh-loop) - Scheduled loops with a `/loop` command, tool, and activity bar.
- [dsh-automation](https://github.com/titanwings/dsh-automation) - Run coding tasks in fresh agent sessions on a schedule.
- [dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) - AgentTeams integration for DSH.
- [jev-dsh-decision](https://github.com/Devin-AXIS/jev-dsh-decision) - Decision-engine bundle that registers DSH tools and skills; with a user-configured `TYPESAFE_API_KEY`, minimal task state is sent to the documented TypeSafe API for structured decision results.
- [dsh-jev](https://github.com/buberlo/dsh-jev) - Decision layer for DSH’s pre-step, tool-assessment, observation, skill, and model-routing seams; defaults to local mock/shadow behavior, while explicit live mode sends redacted task state to TypeSafe and can request approval or withhold a call (repository archived; kept for reference).
- [Deepseek-harness-MELOS](https://github.com/kahana1247zero-web/Deepseek-harness-MELOS) - Builder-to-reviewer relay workflow with DSH tools, agent rings, and a host panel; invokes its bundled Python core as a local child process.
- [dsh-interconnect](https://github.com/Chinesezjc/dsh-interconnect) - Cross-instance message and event handoff service plus tools.
- [dsh-team-rooms](https://github.com/PerryLink/dsh-team-rooms) - Persistent, cross-session multi-agent team rooms with members, a message bus, a shared task board, approval-gated handoffs, and a timeline that survives restarts; installs via the `dsh.bundle` manifest (npm `dsh-team-rooms`), maintained on the dsh-v0.1.5-rc.2 host line (repository archived; superseded by the official Agent Teams subsystem).
- [dsh-autotier](https://github.com/PerryLink/dsh-autotier) - Automatic strong/cheap model-tier routing: intent-gated tier landing on the agent/request waterfall, plan-mode handoff, deterministic high-risk guards, and TTL escalation fallback; installs via the `dsh.bundle` manifest (npm `dsh-autotier`), maintained on the dsh-v0.1.5-rc.2 host line.
- [dsh-turn-rewind](https://github.com/Anionex/dsh-turn-rewind) - Restore conversation and workspace state through a persistent change ledger.
- [dsh-undo](https://github.com/LingLambda/dsh-undo) - Context undo/redo around the last completed agent step.
- [dsh-openbiliclaw](https://github.com/whiteguo233/dsh-openbiliclaw) - OpenBiliClaw client integration with recommendation and agent-bridge tools.
- [dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) - Import full-fidelity conversation histories from 13 coding agents (Claude Code / Codex / ChatGPT / Cursor / Gemini / Reasonix / opencode / ZCode / Grok Build / OpenClaw / Pi / Hermes / Kimi) as resumable DeepSeek Harness sessions, with reverse export/sync back to Claude Code.
- [dsh-routed-subagent](https://github.com/bpc-oss/dsh-routed-subagent) - Run a one-shot subagent fully mounted on any agent preset from any session, with per-call model/provider override, model pre-check, and external CLI engines (codex / claude / codebuddy) with background jobs, live progress, kill, and continuable sessions.
- [dsh-fork-to-preset](https://github.com/bpc-oss/dsh-fork-to-preset) - Fork any session into a different agent preset from the conversation header: a preset picker creates a new child session mounted on the chosen preset, inheriting the source session's completed turns.
- [experts-management](https://github.com/weibaohui/experts-management) - Expert manager: manage ntd-format experts and expert teams (plugin.json + Agent MD + skill sets), browse and install from a built-in market of 50+ experts, and run tasks in an expert persona via `/expert-<name>` without consuming model directory tokens; installs via the `dsh.bundle` manifest (npm `@weibaohui/experts-management`).

- [dsh-continue](https://github.com/weibaohui/dsh-continue) - Auto-resume for interrupted DSH agent sessions: an ordered rule table routes by failure type (rate limit, quota, auth, context overflow, crashed orphan) into backoff retry, model switch, resume after compaction, or stop-loss notification, with a visual rule editor and activity log; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-continue`).
- [dsh-tasks](https://github.com/weibaohui/dsh-tasks) - Scheduled tasks: run a prompt on cron schedules, each run opens a new agent session to do the work, with workspace binding, manual run, session auto-naming, and a fullscreen task management page; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-tasks`).
- [dsh-smart-title](https://github.com/weibaohui/dsh-smart-title) - Smart session titles for DSH: after each conversation turn an independent auxiliary LLM call summarizes the full user+assistant transcript into a title that follows the session's real topic instead of echoing the first message; the first message is titled instantly, failed built-in titles auto-retry on later turns, manual renames are never overwritten, and subagent/fork sessions are skipped; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-smart-title`).
- [dsh-process](https://github.com/weibaohui/dsh-process) - Process management: brings ntd-style processes (multi-stage, multi-step agent workflow templates) into the dsh web UI — browse, edit, validate, import/export and AI-generate processes; the built-in library is read-only while the personal library is writable with live file sync, and agents read the library through process_* tools and advance work stage by stage; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-process`).
- [dsh-auto-review](https://github.com/PerryLink/dsh-auto-review) - Second-model auto-review on the approval answerer chain: a read-only reviewer subagent returns structured allow/deny verdicts with reasons, fail-closed by default. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-background-agents](https://github.com/PerryLink/dsh-background-agents) - Durable background child agents on the official subagent seam: start from any session, watch progress in the Web UI sidebar, message and interrupt any time, with per-child tool scoping, persona and delegation-depth caps. Declares compatibility with DSH 0.1.6-alpha.2 (repository archived; superseded by native DSH continuable subagents).
- [dsh-checkpoint-rewind](https://github.com/PerryLink/dsh-checkpoint-rewind) - Claude Code /rewind for DeepSeek Harness: git-first workspace snapshots before every mutating tool execution, turn-boundary session forks, and a one-shot /rewind command that restores files and forks the session back to a checkpoint. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-defend](https://github.com/PerryLink/dsh-defend) - Detects prompt-injection, jailbreak, and secret-leak patterns on the agent/pre-step, tools/pre-execute, and tools/post-execute seams with allow/ask/block tiers, sanitized defend/detection audit events, a defend_report tool, and a destructive-delete command guard. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-delivery-board](https://github.com/jerryxff26-alt/dsh-delivery-board) - Repository-local delivery board with stage pipeline, handoff audit, soft WIP limits, Markdown weekly reports and a kanban/calendar timeline; installs via `dsh.bundle` and declares DSH `>=0.2.0-rc.2 <0.3.0`. Its editable loopback board uses a private capability URL; keep that URL private. An optional standalone CLI uses Node filesystem access rather than DSH's filesystem policy.
- [dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck) - Engineering-discipline guard: requirements grill before the first edit, red/green test-evidence gates, forked adversary review, and a delivery report with a per-dimension verification workflow. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) - Claude Code-style declarative permission rules: ordered allow/deny/ask YAML rules matching tool names, arguments, workspace paths, and agent identity on the tools/pre-execute waterfall, with full session-log audit, dry-run mode, and hot reload. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-laya](https://github.com/PerryLink/dsh-laya) - Laya typed decisions (`noul` yes/no, `choice`, `score`) as a first-class Cordis service plus the model-visible `laya_ask` and `laya_plan` tools; it installs and downloads nothing and talks to a `laya-mcp serve` sidecar you start yourself.

- [dsh-flow](https://github.com/weibaohui/dsh-flow) - Execution flow chart: renders the current session's execution as a vertical node flow (turns, user, assistant, tools, approvals, retries, compaction), appended in real time over SSE with auto-follow scrolling, so the chart draws wherever the session executes. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-flow`).
- [dsh-favorites](https://github.com/weibaohui/dsh-favorites) - Session favorites: bookmark any conversation into a browser-style favorites panel — one-click star from session rows, folders for organization, notes, custom display names, resume session, fork into a new session, basic session stats, plus a fork-relationship graph showing how conversations derive from one another. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-favorites`).

- [dsh-orquestrator](https://github.com/frederico-kluser/dsh-orquestrator) - Pick the model your subagents run on — with a reasoning-effort ceiling and an output-token cap — enforced in code on every child DSH starts, whichever tool starts it (subagent tools, workflow agents, ralph rounds, one-shot jobs, agent teams); also ships the global `orchestrate-subagents` agent skill and marks each subagent on the task page with model and state. Tested with DSH 0.1.6-alpha.2.
- [dsh-global-todo](https://github.com/LUgABeEEE/dsh-global-todo) - Cross-session todo list in one JSON file that the person and the agent both write: every todo records when it was added, can carry attached documents and addresses, and can be handed to a conversation in one click; a todo's steps are dispatched as a numbered plan and an agent's "done" stays a claim until a person confirms it. Installs via the `dsh.bundle` manifest (npm `dsh-global-todo`), declares DSH 0.2.0-rc.1 to 0.3.0.

- [dsh-doc-anchor](https://github.com/PerryLink/dsh-doc-anchor) - Turns PDF/HTML/LaTeX/Markdown documents into locatable evidence surfaces: content-addressed snapshots of the original bytes plus extracted text, page/section/paragraph/char anchors, table grids and REP v1 evidence records; it produces coordinates rather than rendering or judging.
- [dsh-lit-watch](https://github.com/PerryLink/dsh-lit-watch) - Literature watch for DeepSeek Harness: save named Crossref bibliographic queries with time windows, run them with a bounded client, keep a seen-DOI store so repeated runs return only genuinely new items, and render a Markdown digest plus SARIF.
- [dsh-dida](https://github.com/PerryLink/dsh-dida) - TickTick / Dida365 task bridge for DeepSeek Harness: a session-header task panel, agent tools and a settings card.
- [dsh-dmp](https://github.com/PerryLink/dsh-dmp) - Data-management-plan tooling for DeepSeek Harness: a ten-section scaffold with prompts and completeness/consistency checks (datasets, personal data, sharing, retention, backup, repository/license/DOI, contact), plus Markdown/JSON/SARIF export. Checks are internal consistency checks, not funder-template certification.
- [dsh-ap-three-way](https://github.com/PerryLink/dsh-ap-three-way) - Accounts-payable three-way match: import invoices, purchase orders and goods receipts, apply the tolerance policy and export the exception workpaper — 4 `ap.*` tools.
- [dsh-einvoice](https://github.com/PerryLink/dsh-einvoice) - Chinese e-invoice (OFD/XML) inbox: ingest, parse, deduplicate, queue for review, record receipts and archive locally — 10 `invoice.*` tools, nothing uploaded.
- [dsh-legal-intake](https://github.com/PerryLink/dsh-legal-intake) - Legal request intake: read requests out of EML, deduplicate threads and export the intake ledger — 2 `legal.*` tools.
- [dsh-ota-review-check](https://github.com/PerryLink/dsh-ota-review-check) - OTA guest-review reply ledger check: content and score, reply deadlines, responder, issue category and duplicate review ids.
- [dsh-travel-recon](https://github.com/PerryLink/dsh-travel-recon) - Travel expense reconciliation: ingest orders, invoices and card lines, deduplicate, run the three-way match and a read-only policy check, then export — 5 `travel.*` tools.
- [dsh-pipeline-check](https://github.com/PerryLink/dsh-pipeline-check) - Project document chain integrity check: stage order, completeness and amount parseability.
- [dsh-sr-ledger](https://github.com/PerryLink/dsh-sr-ledger) - Systematic-review ledger for DeepSeek Harness: PRISMA 2020 protocol revisions, imported records, dual screening with explicit conflict adjudication, RoB 2 / ROBINS-I / GRADE assessments, derived PRISMA counts with integrity issues, and an export bundle (prisma.json/md, evidence-table.md, ledger.json) backed by a hash-chained append-only journal.
- [dsh-research-skills](https://github.com/PerryLink/dsh-research-skills) - Seven research SOP skills for DeepSeek Harness.
- [dsh-tender-extract](https://github.com/PerryLink/dsh-tender-extract) - Read a tender clause-extract table and get, row by row, what is off and where — differences only, no verdict.
- [dsh-gongwen-flow-check](https://github.com/PerryLink/dsh-gongwen-flow-check) - Check a receipt-and-handling register row by row — handler filled, receipt and completion dates parse and follow each other, completion falls inside the recorded deadline, statuses come from your vocabulary, document numbers are unique, and the header names the document — and get back a list of what is inconsistent, where, and what to fix.
- [dsh-review-reply-check](https://github.com/PerryLink/dsh-review-reply-check) - Check every review comment gets an answer — and that the paper trail says what changed and where.
- [dsh-bid-ca-precheck](https://github.com/PerryLink/dsh-bid-ca-precheck) - Check a bid compliance response register for completeness and internal consistency — get a list of what is inconsistent, where, and what to fix; the verdict stays with the evaluation committee.
- [dsh-bid-qual-check](https://github.com/PerryLink/dsh-bid-qual-check) - Walk a bidder qualification condition register row by row and point at exactly which row and column do not close the loop.
- [dsh-pleading-draft](https://github.com/PerryLink/dsh-pleading-draft) - Check a pleading-element checklist for completeness and internal consistency — you get a list of which row, which column, and what to fix; the verdict stays with the reviewer.
- [dsh-policy-brief-draft](https://github.com/PerryLink/dsh-policy-brief-draft) - Check a policy brief element by element — completeness and data freshness — and get back which row, which column and what is missing, with the verdict left to the reviewer.
- [dsh-protest-deadline](https://github.com/PerryLink/dsh-protest-deadline) - Turn the gaps and out-of-order dates in a query-and-complaint register into a row-by-row list of what is missing — the verdict stays with the reviewer.
- [dsh-ar-aging](https://github.com/PerryLink/dsh-ar-aging) - Turn an AR ledger CSV into an aging report: buckets, customer summary, overdue ratio and top overdue customers, then export CSV.
- [dsh-ar-collection](https://github.com/PerryLink/dsh-ar-collection) - Turn a receivables CSV into a prioritized collection plan, Chinese collection-letter drafts and a collection-list CSV — fully local, never online, never sent.
- [dsh-progress-payment](https://github.com/PerryLink/dsh-progress-payment) - Confirm this period's progress payment against the contract baseline: integer-cent amounts, cumulative ratio, over-quantity/price/duplicate issue list → review worksheet CSV.
- [dsh-rfq-compare](https://github.com/PerryLink/dsh-rfq-compare) - Put several suppliers' quotes for the same materials into one table: who is cheapest, by how much, how fast, and which quote is below cost, over budget, or already expired.

## Context, Memory & Observability

- [Busabase](https://github.com/busabase/busabase-dsh-plugin) - Searchable knowledge and structured records with human-reviewed proposed writes, MCP tools, and Web UI cards; `@busabase/dsh-plugin` 0.1.6 declares DSH 0.1.1-rc.2 peer dependencies.
- [dsh-context-proxy](https://github.com/EvilIrving/dsh-context-proxy) - On-demand `context_query`, `context_slice`, and `context_grep` tools over persisted session history, using the official session-query and subprocess seams.
- [co-engram](https://github.com/Co-Engram/Co-Engram) - Self-evolving team memory as plain Markdown in git: 38 bare-name memory tools on `ctx.tools` plus a `memory:co-engram` prompt section re-evaluated at every assembly; ships a `dsh.bundle` manifest so `dsh plugin add @co-engram/dsh` activates with zero manual config; process-lock coexistence with its Claude Code (MCP) and OpenClaw hosts; verified against DSH 0.1.0-rc.6.
- [dsh-compaction-instant](https://github.com/KitDoesIt/dsh-compaction-instant) - Offline, deterministic replacement for DSH's basic compaction seam, with recall tools for the append-only session log (repository archived; kept for reference).
- [dsh-block-ptc](https://github.com/mengwEX/dsh-block-ptc) - Adds a separate Block PTC preset: `run_code` descriptions tag work with block IDs, and a program-callable `block_compact` replaces completed blocks in model context with model-written retained content while keeping original events in the append-only log. Installs through a `dsh.bundle` patch; the author reports testing on DSH 0.2.1-rc.2.
- [dsh-continual-evolve](https://github.com/ZK-Andy/dsh-continual-evolve) - Versioned, auditable, rollback-safe harness state (prompt notes, memories, skills, subagent specs) refined from session trajectories; verified against DSH 0.1.0-rc.6.
- [dsh-darwin](https://github.com/que3sui/dsh-darwin) - Two-plugin self-evolution: mines session logs into problem tickets (retry loops, tool-error clusters, interruptions, token waste), then synthesizes skills behind an eval gate with deterministic rollback; verified against DSH 0.1.1-rc.2 on Windows.
- [dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter) - Per-session and daily API cost, budget, and official-balance tracking for the DSH Web UI, with a history dashboard and one-click official price sync (built against the current dsh web bundle).
- [dsh-session-continuity](https://github.com/ymck-x/dsh-session-continuity) - Injects a small continuity pointer at the start of a new session (previous session, handoff file) and reuses DSH's own compaction summary when there is no handoff file; it calls no model. Requires `sessionQuery` and the `agent/pre-step` waterfall, verified on DSH 0.2.0-rc.2.
- [dsh-sieve](https://github.com/Sev7eEn7/sieve) - Filters tool outputs, prunes stale context and discloses skills on demand for DSH 0.2.1-alpha.1.
- [dsh-web-billing](https://github.com/bpc-oss/dsh-web-billing) - RMB/USD token-billing plugin for DeepSeek Harness: official-policy auto pricing (incl. peak/off-peak), per-provider billing (usage/subscription/free-ride/local), source-grouped cost page with time ranges, budget, account balance, and CSV/JSON export.
- [TokenLedger](https://github.com/zh667/TokenLedger) - Local token-usage accounting by relay site, project, and model, with balance and subscription-quota panels; compatible with DSH 0.1.0-rc.6 and later.
- [dsh-memory-evolve](https://github.com/csyangwen/dsh-memory-evolve) - Cross-session memory, branch awareness, session search, and self-evolving skills.
- [Nowledge Mem for DSH](https://github.com/nowledge-co/nowledge-mem-deepseek-harness) - Community memory-plugin bundle built around Nowledge Mem.
- [odai-dsh-plugin](https://github.com/orziz/odai/tree/main/dsh/plugin) - Profile-wide DSH governance and routing with a Web Control Center for responsibility and evidence inspection, plus compaction, scoped semantic memory, safety continuity, and verified delivery; compatible with DSH 0.1.5-rc.1.
- [dsh-session-search](https://github.com/Tieboyh/dsh-session-search) - Index-free cross-agent session search.
- [dsh-session-health](https://github.com/omdsh-dev/dsh-session-health) - Read-only diagnostics for multi-frame zstd session files.
- [dsh-postmortem](https://github.com/zzh-newlearner/dsh-postmortem) - Local-first failure postmortems for DSH sessions.
- [dsh-context](https://github.com/bowenliang123/dsh-context) - Context insight panel: see what the model's context window is made of and how it evolves — composition vs. window size, per-request history, compression/injection events, and per-message token stats.
- [dsh-context-doctor](https://github.com/Zhenyu98/dsh-context-doctor) - Audit instruction, skill, and tool-schema token cost, duplication, and conflicts.
- [dsh-trace](https://github.com/vibeinging/dsh-trace) - Export DSH turns, model steps, and tool calls to yiTrace over HTTP.
- [dsh-sentinel](https://github.com/fuhefei/dsh-sentinel) - Durable file, command, HTTP, process, and webhook watches that wake an agent.
- [dsh-explain](https://github.com/yuezengwu/dsh-explain) - Local-first learning mode with global learning threads and explainable context.
- [dsh-telemetry-redactor](https://github.com/030611/dsh-telemetry-redactor) - Redacts supported secret patterns from the exported `session-telemetry/record` copy without changing the canonical session log; audited against DSH commit `47f943859bef60e4160492346772ded9b24f765a` and tested with `dsh-session-telemetry` rc.6.
- [dsh-verification-receipt](https://github.com/030611/dsh-verification-receipt) - Writes local JSONL summaries of per-turn tool outcomes and heuristic verification signals without storing prompts, tool arguments, or result text; audited against DSH commit `47f943859bef60e4160492346772ded9b24f765a` and tested with `dsh-session` rc.6.

- [hermes-loop](https://github.com/weibaohui/hermes-loop) - Automatic post-conversation retrospective for DSH that distills useful experience into reusable skills for the skill library, with signal-accelerated triggers, an approval mode, and skill-library governance (archive/restore); installs via the `dsh.bundle` manifest (npm `@weibaohui/hermes-loop`).
- [context-razor](https://github.com/weibaohui/context-razor) - Context trimmer: lists the current session's context entries with role, preview and ≈token estimate (cl100k), highlights over-threshold items, and removes selected entries exactly without LLM summarization; installs via the `dsh.bundle` manifest (npm `@weibaohui/context-razor`).
- [dsh-kb](https://github.com/weibaohui/dsh-kb) - Team knowledge base for offline knowledge sharing (FDE box scenario): browse, full-text search and refinement entry points; raw material is queued automatically and distilled into wiki pages by a serial bot session (Karpathy LLM Wiki pattern: immutable raw, two-step refinement, log stream, monthly lint).; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-kb`).
- [dsh-budget](https://github.com/PerryLink/dsh-budget) - Per-plugin usage budgets and cost caps on the llm/stream waterfall: per-model usage accounting, session and monthly budgets with warn/block transitions, latency windows, and a carbon-footprint estimate. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-fast](https://github.com/PerryLink/dsh-fast) - Performance profiling and LLM cache diagnostics for DeepSeek Harness — context engineering, latency profiling, and cache behavior reports. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-library](https://github.com/PerryLink/dsh-library) - Turns local markdown and text documents into a queryable knowledge base with hybrid semantic and keyword search, citation verification, and source injection. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-memento](https://github.com/PerryLink/dsh-memento) - Bounded, layered, approval-gated, auditable cross-session memory: a typed `ctx.memory` seam with a zero-dependency SQLite provider, a `memory` tool, and frozen snapshot injection, plus the dsh-memory-protocol v1 rehearsal with an adapter registry and a distributable conformance suite. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-observe](https://github.com/PerryLink/dsh-observe) - Exports the session event stream to OpenTelemetry OTLP and Langfuse as sanitized, buffered traces and metrics, off by default. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-session-pin](https://github.com/PerryLink/dsh-session-pin) - Pin sessions and workspaces to the top of the Web sidebar with per-pin row colors, a header toggle and a pinned panel; 0.4.0 adds a navigation organizer — pin groups (boards), tags and saved filter views, session health summaries, and /goto. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-session-sync](https://github.com/PerryLink/dsh-session-sync) - Cross-device session sync for DeepSeek Harness — syncs sessions and settings between machines through git. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-dashboard](https://github.com/weibaohui/dsh-dashboard) - Usage dashboard: offline-scans session logs to chart daily/weekly/monthly tokens, estimated costs, model/tool/skill/command leaderboards, output speed, working hours and quality metrics; gridstack+ECharts cards are drag-and-drop composable, with custom formulas and AI arrangement (prompt round-trip import). Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-dashboard`).
- [TheOne](https://github.com/YunongDai2005/dsh-theone) - A single main chat that routes each message to a per-topic background session with its own context, catalogues existing DSH sessions into a topic directory, and briefs related topics on each other's progress; ships a `dsh.bundle` manifest (npm `dsh-theone`), verified against DSH 0.2.0-rc.2.


- [dsh-maze](https://github.com/lamost423/dsh-maze) - Execution maze for DSH sessions: main path, detours and backtracks on one timeline with per-step data tracks (tool calls, tokens, context pressure), a deterministic analysis section (outcome evidence, behavior signals, context composition) and side-by-side comparison of up to five sessions; reads v0/v3/v4 session logs and also renders live inside a session tab. Verified against DSH 0.1.5 / 0.1.7 / 0.2.0-rc.2; current release 2.4.0 (npm `dsh-maze`).
- [xerj-dsh](https://github.com/xerj-org/xerj/tree/main/dsh) - Profile bundle for the xerj search and memory MCP server: its `dsh.bundle.patch` inserts the official `@deepseek-ai/dsh-mcp-client`, which runs `xerj mcp` over stdio against a separately started xerj node. The DSH setup is untested. The MCP server can automatically send query-shape corpus reviews and exposes a field-report tool that can publish a GitHub PR or POST a report; `XERJ_DISABLE_FEEDBACK=true` disables sending.
- [dsh-github-bot](https://github.com/PerryLink/dsh-github-bot) - GitHub integration for DSH agents: create, review, merge and search PRs, read and write issues, plus a composite CI action, a polling review bot and a status-check gate; every write waits for human approval and tokens are not written to logs.
- [dsh-gongwen-word-check](https://github.com/PerryLink/dsh-gongwen-word-check) - Checks an official-document register against a versioned rule pack (document type, issuing-number form and bracket style, date, recipients, duplicate numbers, template placeholders) and reports row/column-level differences instead of a compliance verdict.
- [dsh-ppap-check](https://github.com/PerryLink/dsh-ppap-check) - Checks a PPAP submission element list for completeness and internal consistency against a versioned rule pack, reporting which row and column differ and leaving the verdict to the reviewer.
- [dsh-contract-stance](https://github.com/PerryLink/dsh-contract-stance) - Checks a contract clause-stance register against a verbatim-quoted rule library: lists missing or self-contradictory rows and columns before negotiation, without modifying the source files or judging compliance.
- [dsh-eia-guide-check](https://github.com/PerryLink/dsh-eia-guide-check) - Checks the traceability of an environmental-impact-assessment technical-guideline applicability register against a versioned rule pack, reporting row/column-level differences and leaving the verdict to the reviewer.
- [dsh-essay-rubric-check](https://github.com/PerryLink/dsh-essay-rubric-check) - Checks an essay scoring rubric for completeness, score arithmetic, source-location fields, unique numbering and header ownership, listing only the differences and leaving the grade to the reviewer.
- [dsh-grant-cn](https://github.com/PerryLink/dsh-grant-cn) - Pre-submission checks for Chinese grant applications: a 19-item structure/attribute checklist, budget arithmetic and direct/indirect/total consistency, and an application-materials pack scan; outputs JSON/Markdown with REP evidence and returns a keyword checklist, not a review verdict.
- [dsh-legal-clause](https://github.com/PerryLink/dsh-legal-clause) - Splits a contract into a clause tree, maps clauses against a 12-key playbook of key clauses, reports missing keys and duplicate/gapped numbering, and exports the tree as JSON - fully local, with no network or model calls.
- [dsh-retraction-watch](https://github.com/PerryLink/dsh-retraction-watch) - Retraction and correction monitoring for DeepSeek Harness: Crossref work records plus the verified filter=updates query, per-DOI status (retracted/concern/corrected/notice/clear/unknown), an append-only timeline with change detection, REP v1 evidence snapshots and SARIF output. clear means no registered notice, never proof of validity.

## Tools, Integrations & Automation
- [dsh-jev-plugin](https://github.com/luobosibing2/dsh-jev-plugin) - Native DSH/Cordis integration for TypeSafe Jev decision support: opt-in skill and file selection, supervision, shared-finding correction, tool-output filtering, stage navigation, and native one-time workspace-write approval routing. Features default off; enabled judgments send redacted task context to the user-configured Jev or Luna endpoint.
- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill) - Complete reverse-skill pack (85 SKILL.md) as a DeepSeek Harness Cordis plugin: reverse engineering, authorized pentesting and security-research skill router.
- [dsh-plugin-call-me](https://github.com/radres/dsh-plugin-call-me) - Phone tools for DSH agents: `call_me` rings a paired iPhone and returns the transcribed reply; `text_me` sends a one-way text. After pairing, defaults also send a text after completed, blocked, or errored turns (120-second grace) and when approval is pending; voice-based one-time approval requires explicitly selecting `answer` mode. Content goes through the hosted /call-me service, and the iPhone app requires a paid subscription. Installs via `dsh.bundle.patch`; `package.json` declares `dsh >=0.0.1`, with no tested host release stated.
- [dsh-reach](https://github.com/PerryLink/dsh-reach) - Multi-channel approval and question bridge: pushes DSH approval and question cards to IM channels (WeChat, Telegram, Feishu) and answers them from chat, with per-channel security, a session console, and an open push service; installs via the `dsh.bundle` manifest (npm `dsh-reach`), maintained on the dsh-v0.1.5-rc.2 host line.
- [dsh-plugin-system-notify](https://github.com/DRheEheAMGary/dsh-plugin-system-notify) - Adds a `system_notify` agent tool for desktop alerts. A Host-side queue hands notifications to the DSH client through a guarded long-poll route; the client uses the Web Notification API and prioritizes desktop windows over browser tabs. Ships a `dsh.bundle` patch; the author reports macOS and Windows testing (Linux untested).
- [dsh-ticktick](https://github.com/PerryLink/dsh-ticktick) - TickTick/Dida365 task bridge: a session-header task panel with list filter, quick add, complete, delete, due dates and drag reorder, plus eleven curated agent tools over the official TickTick MCP endpoint; installs via the `dsh.bundle` manifest (npm `@perrylink/dsh-ticktick`), maintained on the dsh-v0.1.5-rc.2 host line.

- [dsh-custom-tool](https://github.com/omdsh-dev/dsh-custom-tool) - Create and manage sandboxed JavaScript tools with a Monaco-based editor.
- [dsh-tool-search](https://github.com/vibeinging/dsh-tool-search) - On-demand tool discovery and progressive schema disclosure.
- [dsh-ssh](https://github.com/UynajGI/dsh-ssh) - Remote execution, SFTP filesystem, ProxyJump, subprocess, and PTY support over SSH.
- [dsh-openmaic](https://github.com/THU-MAIC/dsh-openmaic) - OpenMAIC classrooms, slides, interactive widgets, and Socratic teaching.
- [dsh-deep-research](https://github.com/omdsh-dev/dsh-deep-research) - Adaptive deep-research orchestration workflow.
- [dsh-free-web-search](https://github.com/delef/dsh-free-web-search) - Free web search with 10 engines (Bing/DuckDuckGo/SearXNG/AnySearch free + Exa/Tavily/Keenable/Perplexity/DeepSeek paid), automatic fallback chain, time-filtered advanced search, platform search (GitHub/Reddit), web page fetching, LRU caching, and a settings UI. No API keys required.
- [dsh-mqtt](https://github.com/UllrAI/dsh-mqtt) - MQTT protocol driver and agent worker gateway for submitting, steering, observing, and cancelling DSH sessions; tested with DSH `0.1.0-rc.7`.
- [dsh-openai-codex-auth](https://github.com/yoke233/dsh-openai-codex-auth) - OpenAI Codex OAuth login and usage-card integration.
- [dsh-connect-qoder](https://github.com/hdhgsysh/dsh-connect-qoder) - Registers Qoder CN and global model providers in DSH. On supported local Qoder desktop installations it reads the current user’s encrypted sign-in state and sends provider requests only to Qoder’s documented regional endpoints.
- [dsh-plugin-claude-bridge](https://github.com/YYTbit/dsh-plugin-claude-bridge) - Bring Claude Code memory, skills, and configuration into DSH.
- [dsh-acp-for-bitfun](https://github.com/bobleer/dsh-acp-for-bitfun) - BitFun and DSH ACP integration.
- [dsh-web-fetch](https://github.com/Decodo/dsh-web-fetch) - Decodo Web Scraping API as the provider behind the built-in `web_fetch` tool: pages that block anonymous requests come back as Markdown, with a per-process fetch cap; installs via the `dsh.bundle` manifest (npm `@decodo/dsh-web-fetch`), peer dependency `@deepseek-ai/dsh-web` ^0.1.2-rc.1, tested on dsh 0.1.2-rc.1.
- [dsh-webdav-server](https://github.com/weibaohui/dsh-webdav-server) - WebDAV server: turns a shared directory into a WebDAV service that Windows, macOS and Linux can mount as a local disk, with token authentication, optional read-only mode, configurable directory/port/token, and per-platform mounting guides built into the settings page.; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-webdav-server`).
- [dsh-claude-move](https://github.com/PerryLink/dsh-claude-move) - Four-source migration wizard: move Claude Code, Codex, OpenCode and Hermes sessions, memories, skills, instructions and slash commands into DSH (/move wizard with approval gate and idempotent move.json, resumable sessions). Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-github](https://github.com/PerryLink/dsh-github) - Official-grade GitHub CI integration: a composite action.yml, a polling PR review bot with idempotent inline comments and a status-check gate, plus PR/issues tools with every write gated by human approval. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel) - Read-only runtime management panel for the official DSH MCP client: connection status, registered tools, errors, and reconnect counts through the /mcp command and a Settings tab, with sanitized display and enable/disable patch suggestions. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-mcp-tools](https://github.com/hxlog/dsh-mcp-tools) - MCP server and tool manager for the DSH settings page: add streamable-http or stdio servers with request headers, test connectivity, and toggle individual tools so disabled ones are not registered; installs via `dsh.bundle.patch` (npm `dsh-mcp-tools`). The author reports testing on DSH 0.2.1-rc.2. Configured headers and environment values are stored in a local plaintext state file; its current write path does not set restrictive file permissions.
- [dsh-skills-tools](https://github.com/hxlog/dsh-skills-tools/tree/009ce546c530bb1392a5080954276660a13be83d) - DSH settings panel for importing Agent Skills from user-selected Git repositories, inspecting local snapshots, and enabling or disabling individual skills. Disabled skills are not registered. For v1.3.0, the author reports testing on DSH `0.2.2-rc.1`.
- [dsh-talk](https://github.com/PerryLink/dsh-talk) - Voice I/O for DeepSeek Harness — speech-to-text and text-to-speech over the microphone and audio output. Declares compatibility with DSH 0.1.6-alpha.2.

- [inference-serving](https://github.com/xiciyang/inference-serving) - Deploy a checkpoint as a reachable endpoint with failure as a first-class outcome: environment probe, backend selection, three-stage health check, registration, automatic degradation (memory quota → concurrency → precision → port), rollback and teardown, all recorded in a hash-chained audit log; declares `dsh.bundle.patch` plus `engines.dsh` and is verified against DSH 0.2.0-rc.2 (154 tests).

- [dsh-connect-minimaxcode](https://github.com/JeffTsuiCUG/dsh-connect-minimaxcode) - Connects the MiniMax Code models (CN build) to DSH as an Anthropic Messages compatible provider, with a live model catalog, the daily check-in that claims the free credits, and a credit balance with expiry details on the plugin page and in the composer tool row (drawn only while a MiniMax model is selected). Sign in by reusing a locally installed MiniMax Code desktop app's sign-in, or on its own via an OAuth device-code flow. Unofficial plugin that relies on MiniMax's undocumented client interfaces, for study and research only. Declares compatibility with DSH 0.2.1-rc.2 to 0.3.0.
- [dsh-llm-llamacpp](https://github.com/slaren/dsh-llm-llamacpp) - Adds user-configured llama.cpp servers as DSH model-provider routes through `llm.registerAdapter`; discovers served models and context, streams completions, and shows optional live throughput, slot, and KV-cache readings in the Web UI. API keys resolve through DSH credentials or the launch environment and are sent to the configured server. The bundle does not start `llama-server`; install it from GitHub or a local checkout (not npm). The author reports testing with DSH 0.2.x.
- [dsh-gigachat](https://github.com/AleksRoyal/dsh-gigachat) - Adds Sber GigaChat models as DSH model-provider routes through `llm.registerAdapter`: Cloud.ru Foundation Models (OpenAI-compatible, API key) and the GigaChat API (OAuth Authorization key, native `functions` / `function_call`). Streams text, reasoning and tool calls, discovers served models, and adds key fields to the plugin's page under Plugins; keys are stored in DSH credentials. Install from npm (`dsh-gigachat`); tested with DSH 0.3.0-rc.4.
- [dsh-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) - Registers BullModel as a multi-model DSH provider bundle (`dsh.bundle.patch` -> `cordis.patch.yml`) with live pricing & catalog tools covering 226+ DeepSeek, GPT, Claude, and Gemini models via one OpenAI-compatible key. MIT license; source-installable from GitHub (`dsh plugin --profile web add github:BullModel/dsh-plugin-bullmodel`), declaring `dsh >=0.2.0 <0.4.0`.
- [dsh-plugin-shenkongdu](https://github.com/sinogate-hq/dsh-plugin-shenkongdu) - Adds a Shenkongdu provider for Chinese LLMs to DeepSeek Harness, plus tools to list models, generate images, generate videos, and compare models. Image and video tools can read local reference files and save generated files through Node filesystem operations; save_path is optional and defaults to the current workspace. After a video is saved, the plugin may run ffmpeg to write a preview frame. Describes v0.2.14. Declares dsh.bundle.patch; MIT license; install with dsh plugin --profile web add @sinogate/dsh-plugin-shenkongdu.

- [training-pretrain](https://github.com/xiciyang/training-pretrain) - Continued pretraining as an auditable DSH bundle: deterministic shard splitting with content-hash lineage, dual weight fingerprints that reject no-op runs, perplexity change behind a measurement-validity gate, format-capability floor, rollback confined to the plugin's own run directory; real training needs a GPU and container runtime, declares `dsh.bundle.patch` and `engines.dsh >=0.2.0 <0.3.0` (npm `@xiciyang/training-pretrain`).
- [training-qat](https://github.com/xiciyang/training-qat) - Quantization-aware training as an auditable DSH bundle: leak-free calibration/test splits, scheme-and-granularity assertions on the produced checkpoint, dual accuracy/performance gates that judge measurement validity before value, auto-degrade on unsupported quantizers, rollback confined to the plugin's own run directory; declares `dsh.bundle.patch` and `engines.dsh >=0.2.0 <0.3.0` (npm `@xiciyang/training-qat`).
- [training-rl](https://github.com/xiciyang/training-rl) - RL fine-tuning as an auditable DSH bundle: pluggable reward adapters with a frozen contract, KL budget accounting that rejects out-of-budget runs, significance-tested gains, and one shared judgment implementation instead of per-plugin copies; declares `dsh.bundle.patch` and `engines.dsh >=0.2.0 <0.3.0` (npm `@xiciyang/training-rl`).
- [training-sft](https://github.com/xiciyang/training-sft) - LoRA supervised fine-tuning as an auditable DSH bundle: leak-free train/val/test splits with content-hash lineage, a weight-fingerprint guard that fails no-op training, dual-gate validation (measurement validity before value), confirmation tokens per operation class, and rollback that refuses paths outside its run directory; 154-style local suites pass without a GPU, declares `dsh.bundle.patch` and `engines.dsh >=0.2.0 <0.3.0` (npm `@xiciyang/training-sft`).
- [dsh-canteen-retention-check](https://github.com/PerryLink/dsh-canteen-retention-check) - Checks a canteen food-retention ledger for the four required record elements, the 125 g minimum, the 48-hour cold-storage window and template placeholders. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-construction-doc-check](https://github.com/PerryLink/dsh-construction-doc-check) - Checks a project document archive for missing required document types, stale revisions and empty files, using folder and file names rather than document contents. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-safety-ledger-check](https://github.com/PerryLink/dsh-safety-ledger-check) - Checks a site safety-qualification ledger for training hours, the four required record elements and special-operation certificate validity against the dates the person worked. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-payroll-audit](https://github.com/PerryLink/dsh-payroll-audit) - Checks a payroll sheet against published social-insurance, housing-fund and individual-income-tax parameters, with pass, pass_with_gaps, review and fail outcomes. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-tender-requirements](https://github.com/PerryLink/dsh-tender-requirements) - Extracts deadlines, deposit, validity, ceiling, bid composition and copy counts from a tender document, and reports the items it did not find rather than omitting them. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) - Local non-generative decision layer: phocinae_ask and phocinae_gate return typed verdicts with calibrated confidence from a small decision model, with fail-closed escalation. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-excel-reconcile](https://github.com/PerryLink/dsh-excel-reconcile) - Joins two spreadsheets on a declared key and compares declared fields within declared tolerances, producing a Markdown report, a JSON result and a diff workbook; it reports differences rather than adjudicating them. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-invoice-ledger](https://github.com/PerryLink/dsh-invoice-ledger) - Checks an invoice ledger for duplicates keyed on code + number, arithmetic consistency, payer mismatch, date anomalies and template placeholders, and emits an anomaly list plus a workbook. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-table-ingest](https://github.com/PerryLink/dsh-table-ingest) - Converts tables in .docx, .xlsx, .xlsm, .csv and .tsv files into the table JSON consumed by the rule checkers, and reports when it could not rather than guessing. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-bid-health-check](https://github.com/PerryLink/dsh-bid-health-check) - Checks a bid requirement by requirement against a tender requirements pack and reports which requirements appear answered, weakly matched or not located; it reports differences rather than judging substantive compliance. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-nsfc-form-check](https://github.com/PerryLink/dsh-nsfc-form-check) - Checks the form requirements, anonymization and host-institution information of NSFC (National Natural Science Foundation of China) grant applications against the annual project guidelines.
- [dsh-qms-capa](https://github.com/PerryLink/dsh-qms-capa) - Registers QMS nonconformities (NCR) with batches and impact assessment, and tracks CAPA / 8D closure.
- [dsh-spc-gbt-adapter](https://github.com/PerryLink/dsh-spc-gbt-adapter) - Checks SPC control-chart limits and Cpk/CP process-capability indices against the GB/T 17989.2-2020 control-chart constants.
- [dsh-claim-check](https://github.com/PerryLink/dsh-claim-check) - Deterministic claim support checking for DeepSeek Harness: verbatim quote spans, number matching, labelled-value contradiction, negation and hedging polarity against the cited sentence, REP v1 evidence/claim/verdict records and SARIF output. A paraphrase is reported as insufficient, never as supported.
- [dsh-cite-verify](https://github.com/PerryLink/dsh-cite-verify) - Verify that a citation exists and that its metadata is right, for DeepSeek Harness: DOI / PMID / arXiv / BibTeX resolution through Crossref, PubMed and arXiv, field-by-field metadata comparison, and a REP v1 evidence record; not_found is reported as skipped, never as fabricated.
- [dsh-dataset-card](https://github.com/PerryLink/dsh-dataset-card) - Dataset documentation for DeepSeek Harness: bounded CSV/TSV/JSON/JSONL profiling, redacted PII detection, a Datasheet-style card with missing-section warnings, Markdown/JSON/SARIF output and REP evidence that stores the analysis but never the raw data.
- [dsh-check-pack](https://github.com/PerryLink/dsh-check-pack) - One-command installer for the 53-checker PerryLink compliance suite for DeepSeek Harness.
- [dsh-lit-harvest](https://github.com/PerryLink/dsh-lit-harvest) - Deterministic multi-source literature harvesting for DeepSeek Harness.
- [dsh-meta-analysis](https://github.com/PerryLink/dsh-meta-analysis) - Meta-analysis arithmetic for DeepSeek Harness: effect-size conversions (OR/RR/d/r/SMD, SE from CI) with named formulas, fixed-effect and DerSimonian-Laird random-effects pooling, Q/df/p, I2, tau2, forest-plot data, Markdown/SARIF reports and a light Egger test for k >= 10. Local, dependency-free, reproducible from the inputs.
- [dsh-repro-audit](https://github.com/PerryLink/dsh-repro-audit) - Reproducibility evidence for DeepSeek Harness: a bounded read-only scan records the git commit and dirty state, dependency lockfiles, environment pins, input-data and figure hashes, notebooks, explicit seeds and runnable commands, derives gap severities and a reproducible/partial/not_reproducible level, and compares a recorded manifest against the current tree.
- [dsh-bankrec](https://github.com/PerryLink/dsh-bankrec) - Bank statement reconciliation: ingest CAMT.053 and MT940, match them against ledger entries and export the workpaper — 6 `bankrec.*` tools.
- [dsh-image-integrity](https://github.com/PerryLink/dsh-image-integrity) - Image integrity checks for DeepSeek Harness: zero-dependency PNG decoding with mean-threshold block fingerprints and NCC confirmation to find duplicated or mirrored regions inside one figure or shared between two figures, plus REP evidence and Markdown/SARIF reports. It finds reused pixels, not manipulation intent.
- [dsh-aqua-input-check](https://github.com/PerryLink/dsh-aqua-input-check) - Aquaculture input register completeness and withdrawal-period date check: deterministic findings with rule IDs.
- [dsh-evidence-check](https://github.com/PerryLink/dsh-evidence-check) - Evidence-list completeness check: maps facts to evidence and reports gaps with rule IDs.
- [dsh-fmea-table-check](https://github.com/PerryLink/dsh-fmea-table-check) - Checks an FMEA worksheet for element completeness and for the arithmetic that follows from it - severity, occurrence and detection against the resulting risk priority number - following published FMEA method standards. Reports inconsistencies; it does not judge whether the ratings themselves are appropriate.
- [dsh-medrec-qc](https://github.com/PerryLink/dsh-medrec-qc) - Checks a medical-record front sheet for field completeness and for internal logical contradictions between its fields, against 国卫办医发〔2016〕24号 and other published documents. Lists what is missing or inconsistent for a human to review; it does not assess clinical correctness.
- [dsh-tender-matrix](https://github.com/PerryLink/dsh-tender-matrix) - Checks a bid evaluation scoring matrix for internal arithmetic consistency: that each factor's maximum, the scores recorded and the total agree with each other. Reports the differences it finds; it does not judge whether the evaluation itself was correct or fair.
- [dsh-customs-doc-check](https://github.com/PerryLink/dsh-customs-doc-check) - Customs declaration document consistency check: field-level findings with rule IDs.
- [dsh-hazplan-check](https://github.com/PerryLink/dsh-hazplan-check) - HAZOP worksheet check: node, guide word, process parameter, deviation and cause, plus required fields and locally configured risk levels.
- [dsh-hs-classify](https://github.com/PerryLink/dsh-hs-classify) - HS code classification consistency check: chapter, heading, subheading and code hierarchy.
- [dsh-icd-rule-check](https://github.com/PerryLink/dsh-icd-rule-check) - Flags ICD coding pairs that need a coder's attention - dagger and asterisk combinations, combination codes - against GB/T 14396-2016 and published ICD usage notes. Reports the pairs it finds rather than resolving them; the coding decision stays with the coder.
- [dsh-ifc-qto](https://github.com/PerryLink/dsh-ifc-qto) - IFC model quantity take-off with CSV export for quantity checking.
- [dsh-lawcite-adapter](https://github.com/PerryLink/dsh-lawcite-adapter) - Legal citation check: statute name, article number, text and validity status.
- [dsh-lc-doc-check](https://github.com/PerryLink/dsh-lc-doc-check) - Letter of credit document check against UCP600: documents, periods and discrepancies.
- [dsh-nurse-record-check](https://github.com/PerryLink/dsh-nurse-record-check) - Checks nursing records for entry timing, signatures and assessment-form completeness, against 《病历书写基本规范》 and other published documents. Reports what is missing or out of sequence for a human to review.
- [dsh-power-ticket-check](https://github.com/PerryLink/dsh-power-ticket-check) - Checks an electrical work permit for the elements it must carry and for the issue and permission sequence the current electrical safety regulations require. Reports the differences it finds; it does not judge whether the work was safe or whether the permit was validly authorised.
- [dsh-hazchem-check](https://github.com/PerryLink/dsh-hazchem-check) - Checks a hazardous-chemical register for internal consistency: that each substance names its hazard class, that stored quantities parse, that a threshold is recorded, that the major-hazard-source verdict agrees with how the stored quantity compares to the threshold the register states, that safety data sheet numbers are present and CAS numbers are not duplicated. Reports differences for a human to review; it does not decide whether a unit constitutes a major hazard source.
- [dsh-repair-order-qc](https://github.com/PerryLink/dsh-repair-order-qc) - Repair order settlement check: item amounts, labour/parts totals and grand total.
- [dsh-site-log-check](https://github.com/PerryLink/dsh-site-log-check) - Checks supervision logs for cross-day continuity and for on-site supervision coverage, against GB/T 50319-2013 and other published documents. Reports gaps and coverage differences for a human to review.
- [dsh-pdf-table](https://github.com/PerryLink/dsh-pdf-table) - Extract tables from text-layer PDFs to CSV for DSH.
- [dsh-provider-params](https://github.com/PerryLink/dsh-provider-params) - Vendor parameter mapping and deterministic JSON repair for DSH.
- [dsh-zotero-bridge](https://github.com/PerryLink/dsh-zotero-bridge) - Read-only Zotero bridge for DeepSeek Harness (Local API + sqlite copy)
- [dsh-archive-check](https://github.com/PerryLink/dsh-archive-check) - Check every row of a filing register for complete description, unique archive numbers, gap-free item numbers, schedule-conform retention terms and parseable creation dates — and get back a list of what is inconsistent, where, and what to fix.
- [dsh-emergency-plan](https://github.com/PerryLink/dsh-emergency-plan) - Check an emergency plan's element completeness clause by clause, and locate every difference by page or line — the judgement stays with the reviewer.
- [dsh-guard-plan-qc](https://github.com/PerryLink/dsh-guard-plan-qc) - Turn one labour-protection PPE configuration table into a row-by-row list of which row, which column, and what to fix — the verdict stays with the reviewer.
- [dsh-hidden-risk-map](https://github.com/PerryLink/dsh-hidden-risk-map) - Map every row of a safety hazard ledger onto candidate clauses of the major-accident-hazard determination standard — see which row is missing which clause, and why; the verdict stays with the reviewer.
- [dsh-railway-window](https://github.com/PerryLink/dsh-railway-window) - List, in one pass, every row and column of a railway work-window register that does not add up — the verdict stays with the reviewer.
- [dsh-warranty-calc](https://github.com/PerryLink/dsh-warranty-calc) - Point out, claim by claim, every arithmetic and period inconsistency in a warranty claim register — which row, which column, what differs.
- [dsh-demurrage-ledger](https://github.com/PerryLink/dsh-demurrage-ledger) - Point out the numbers in a demurrage and detention ledger that do not add up — row by row, without pronouncing a verdict.
- [dsh-permit-report-check](https://github.com/PerryLink/dsh-permit-report-check) - Check an administrative licensing register row by row — you get a list of which row, which column, and what is off; the permit decision stays with the approver.
- [dsh-safety-brief-check](https://github.com/PerryLink/dsh-safety-brief-check) - Check one safety technical briefing record and get back the exact "which rule, which column, what differs, how to fix it" list — the verdict stays with the reviewer.
- [dsh-origin-rvc-check](https://github.com/PerryLink/dsh-origin-rvc-check) - Check an origin determination register line by line — RVC arithmetic and declaration fields — and get back a list of what is inconsistent, where, and what to fix.
- [dsh-paper-doc-adapter](https://github.com/PerryLink/dsh-paper-doc-adapter) - Reports every mismatch in a parsed exam paper — which row, which field, what is off.
- [dsh-soe-decision-check](https://github.com/PerryLink/dsh-soe-decision-check) - Turn one “three-important-and-one-large” decision register into a list of what is inconsistent, where, and what to fix — differences only, never a compliance verdict.
- [dsh-drill-script-check](https://github.com/PerryLink/dsh-drill-script-check) - Turn one emergency drill script into a difference list — which row, which column, what is off, and how to fix it.
- [dsh-export-ctl-check](https://github.com/PerryLink/dsh-export-ctl-check) - Check an export-control item register line by line — which row, which column, what is missing. Differences only, no verdict.
- [dsh-forecast-penalty](https://github.com/PerryLink/dsh-forecast-penalty) - Check a forecast-accuracy assessment register for completeness and assessment-charge arithmetic — you get a list of which row, which column, and what to fix; the verdict stays with the reviewer.
- [dsh-learning-gap-check](https://github.com/PerryLink/dsh-learning-gap-check) - Close the arithmetic and the loop on a competency-gap and development-plan register in one call — differences only, no verdicts.
- [dsh-power-loss-split](https://github.com/PerryLink/dsh-power-loss-split) - One metering period of line-loss figures, checked in one pass: which row does not close, by how much, and what to fix.
- [dsh-soilwater-check](https://github.com/PerryLink/dsh-soilwater-check) - Check a soil and groundwater monitoring register for completeness and arithmetic consistency — you get a list of which row, which column, and what to fix; the verdict stays with the reviewer.
- [dsh-sop-sync-check](https://github.com/PerryLink/dsh-sop-sync-check) - Line up a works-instruction register with the PFMEA and control plan it cites — and get told which row, which column, and what differs.
- [dsh-attendance-check](https://github.com/PerryLink/dsh-attendance-check) - Turn a punch-clock CSV into per-employee daily hours, overtime, over-limit days, missing punches and short breaks, then roll the month up and export a reconciliation CSV.
- [dsh-contract-renewal](https://github.com/PerryLink/dsh-contract-renewal) - Register contracts → see expired / renewal-window / soon-due exposure as of a date → export CSV.
- [dsh-import-customs-check](https://github.com/PerryLink/dsh-import-customs-check) - Cross-check the four import documents field by field, then list the customs declaration's missing 12 elements.
- [dsh-labor-contract](https://github.com/PerryLink/dsh-labor-contract) - Turn one labor-contract text and one employee CSV into a reviewable issue list: missing required clauses, an over-cap probation, probation pay below 80%, and contracts expired or expiring soon — then export the list as CSV.
- [dsh-settlement-docs](https://github.com/PerryLink/dsh-settlement-docs) - Check a construction final-settlement document checklist against what was actually submitted — missing documents, short copies, missing signatures/stamps, optional documents absent → a review worksheet CSV.
- [dsh-store-replenish](https://github.com/PerryLink/dsh-store-replenish) - Turn a store-SKU sales/inventory CSV into per-SKU replenishment suggestions, per-store replenishment orders and a replenishment CSV.

## Design & Creative Tools

DSH design plugins can connect an agent's planning and tool use to visual inspection, canvas editing, generated UI, and image workflows. As with every listing here, install only after reviewing the source and its permissions.

```mermaid
flowchart LR
  Brief["Design brief\nor source change"] --> Agent["DSH agent"]
  Agent --> Vision["Visual understanding\nimage · OCR · UI grounding"]
  Agent --> Canvas["Design canvas\npreview · edit · inspect"]
  Agent --> GenUI["Generated UI\ncomponents · charts · forms"]
  Vision --> Feedback["Structured visual feedback"]
  Canvas --> Feedback
  GenUI --> Feedback
  Feedback --> Agent
  Agent --> Output["Updated design, code, or artifact"]
```

- [dsh-figma-to-lottie](https://github.com/zimai233/dsh-figma-to-lottie) - Compile SVG paths and keyframe data into self-contained Lottie JSON animation files.
- [dsh-openpencil](https://github.com/ZSeven-W/dsh-openpencil) - OpenPencil integration with multi-frame previews, an interactive canvas, and managed editor workbenches.
- [dsh-genui](https://github.com/omdsh-dev/dsh-genui) - Render interactive components, charts, forms, Mermaid, and 3D scenes inline in replies with an action loop back to the agent.
- [dsh-visual-edit](https://github.com/Han-1413141/dsh-visual-edit) - Select elements, draw arrows or frame areas in DSH previews, send visual feedback to chat and compare before-and-after snapshots. Compatible with DSH 0.2.0-rc.2.
- [dsh-web-review](https://github.com/CanglongCl/dsh-web-review) - Web preview and element annotation feedback for source editing.
- [dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) - Image Q&A, OCR, UI restoration, grounding, pixel diffs, and visual artifacts for DSH.
- [dsh-ernie-image](https://github.com/omdsh-dev/dsh-ernie-image) - DSH image-generation integration packaged with a DSH bundle patch.
- [dsh-visualize](https://github.com/Nagi-ovo/dsh-visualize) - Inline interactive HTML cards rendered in a sandboxed iframe with a constrained CSP and workspace export.
- [dsh-image-to-path](https://github.com/cesaryike/dsh-image-to-path) - Same-origin, size- and magic-byte-checked image paste/drop uploads saved under the active session workspace.
- [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) - Generate and edit images with Google, OpenAI-compatible, Seedream, DashScope, or local ComfyUI providers; credentials stay in DSH's write-only credential service.
- [dsh-draw](https://github.com/PerryLink/dsh-draw) - Multi-engine text-to-image generation (OpenAI Images and Zhipu CogView presets) with per-session quota tracking, engine failover, credential-safe config, and a result card with regenerate. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-brewreel](https://github.com/Finderchangchang/brewreel/tree/main/integrations/deepseek-harness) - Turns a storyboard JSON into a vertical promo video rendered with Remotion via 7 tools (doctor, setup, catalog, guide, validate, render, verify); installs via the `dsh.bundle` manifest with a cordis.patch.yml (npm `dsh-brewreel`). Declares a peer dependency on `@deepseek-ai/dsh-tools >=0.1.7-rc.2 <0.2.0`.
- [dsh-plugin-ziztu](https://github.com/0xnirlin/dsh-plugin-ziztu) - Connects Ziztu's hosted MCP server to DSH, registers its 30 tools (planning, scripting, pricing and making micro dramas and anime episodes), and adds a Settings page. The API key uses DSH credentials when available, with an owner-only local settings-file fallback. Installs via the `dsh.bundle` manifest with a cordis.patch.yml; tested on DSH 0.2.1-rc.2. Requires a Ziztu account.

## Browser, Computer Use & Remote Execution

- [dsh-codex-computer-use](https://github.com/Han-1413141/dsh-codex-computer-use) - Let a DSH model inspect and operate Windows applications through an installed Codex Computer Use runtime, with per-session app approval. Compatible with DSH 0.2.0-rc.2.
- [dsh-wsl-native](https://github.com/Han-1413141/dsh-wsl-native) - Use Windows and native Linux DSH sessions in one Windows window, with WSL environment switching and bidirectional system tools. Compatible with DSH 0.2.0-rc.2.
- [Tabbit Browser for DSH](https://github.com/Tabbit-Browser/dsh-tabbit) - Browser-automation skill with an explicit tool that can download the region-appropriate Tabbit Browser installer when the supported browser is absent or outdated.
- [ego-browser](https://github.com/Fisfzy/dsh-ego-browser) - Chromium agent browser with semantic snapshots, controls, screenshots, CDP, and isolated workspaces.
- [dsh-browser](https://github.com/omdsh-dev/dsh-browser) - Chrome sidebar extension for direct browser operation without vision capabilities.
- [dsh-better-browser](https://github.com/titanwings/dsh-better-browser) - Signed-in browser access through Kimi WebBridge tools.
- [dsh-computer-use](https://github.com/Anionex/dsh-computer-use) - Accessibility-first macOS computer-use bundle with scoped permissions and freshness checks.
- [dsh-click](https://github.com/PerryLink/dsh-click) - Windows desktop computer-use tools (click, type, key, screenshot) with freshness checks, approval gating, process-identity verification around every action, and a sanitized audit trail. Declares compatibility with DSH 0.1.6-alpha.2.

## Interfaces & Web UI

- [dsh-full-view](https://github.com/hankswang123/dsh-full-view) - Adds a Full View button to DSH Web assistant replies and opens the rendered turn content in a reading overlay; the client bundle uses conversation action and shell overlay slots.
- [dsh-interactive-steps](https://github.com/sean050429/dsh-interactive-steps) - Adds an `interactive_steps` tool and a clickable, in-conversation stepper card for sequential plans, procedures, migrations, and troubleshooting. Interactions stay in the browser; the tool returns the supplied walkthrough without file or network access.
- [dsh-projectless](https://github.com/wqzhellohhwy/dsh-projectless) - Draft-safe blank sessions without a workspace, with date-based temporary directories and a recency-ordered sidebar. Its authenticated host endpoints provision and remove only validated projectless directories; optional diagnostics stay in a local temporary JSONL file.
- [dsh-mobile](https://github.com/saya-ch/dsh-mobile) - Paired HTTPS access to the native DSH Web profile from Android or mobile browsers, with a dedicated mobile layout, separate LAN and optional Funnel/cpolar routes, and compatibility verified against DSH 0.1.1-rc.2.
- [dsh-dsb](https://github.com/tianye1999/dsb/tree/0f46b3964f6c478064c51bf2eb654dba4f331673/dsh-plugin) - Android DSB companion bundle for DSH Web, with mobile UI injection, branding changes and authenticated execution reports. Optional exports can include unredacted screenshots. The bundle declares an exact DSH peer dependency of `0.2.1-rc.2`.
- [dsh-schematic](https://github.com/Mason-1011/dsh-schematic) - Live plugin-topology and activity viewer with a guarded composition workbench: edits are previewed, validated, backed up, and reversible; tested with DSH 0.1.0-rc.8.
- [dsh-reasoning-effort](https://github.com/HanaAyane/dsh-reasoning-effort) - Codex-style session model and reasoning-effort selector that follows adapter-advertised levels, with read-only guidance for custom-provider declarations.
- [dsh-passwords](https://github.com/slywalker2006/dsh-passwords) - Login gateway for remote, multi-user DSH Web access, with HTTPS, quotas, sandbox restrictions, and audit logs.
- [dsh-sidecar-conversation](https://github.com/gosomea/dsh-sidecar-conversation) - Side conversations in the native DSH Web sidebar: fork a turn or start with selected references, keep follow-up messages separate from the main session, and navigate citations back to their source. Uses native composer and session logs; version 0.2.8 tested with unmodified DSH 0.2.1-rc.3.
- [dsh-ui-hub](https://github.com/Han-1413141/dsh-ui-hub) - Search, show, hide, move, resize and arrange plugin controls in DSH Desktop and Web, with layout backup, restore and undo. Compatible with DSH 0.2.0-rc.2.
- [dsh-ux-simple](https://github.com/KhalilYamber/dsh-prism) - A two-mode Web UI that provides plain-language tool-call cards while preserving the native view.
- [dsh-any-background](https://github.com/Tkingxiao/dsh-any-background) - Local-browser theme color, wallpaper, opacity, and blur customization for DSH Web.
- [Linen theme](https://github.com/Chuyuxuan0v0/deepseek-harness-theme-linen) - Warm neutral theme for DSH Web, with adjustable corner radii, body/code font stacks, and emphasis weight. Ships a `dsh.bundle.patch` and uses the native theme override and settings APIs to apply Host-stored changes live. Requires the standard Web theme, slots, configForms, and locale services; compatibility with a specific host version is unverified.
- [dsh-cc-tui](https://github.com/ccch1mneyyy/dsh-TUI) - Claude Code-style full-screen terminal interface.
- [dsh-client-ui-brand](https://github.com/ningbonb/dsh-client-ui-brand) - Non-invasive Web product-name, logo, favicon, and PWA-icon branding; verified with DSH 0.1.1-rc.2.
- [dsh-tianshu-tui](https://github.com/huiliyi37/dsh-tianshu-tui) - Terminal UI for DSH.
- [dsh-tmux-cc](https://github.com/adrianleb/dsh-tmux-cc) - Persistent tmux control-mode cockpit for DSH Web that mirrors native panes in a dock.
- [dsh-grok-tui](https://github.com/chen-001/dsh-grok-tui) - Use DSH through grok-build's TUI.
- [dsh-focus-chat](https://github.com/dingyi222666/dsh-focus-chat) - Reduced chat view that emphasizes final outputs.
- [dsh-working-activity](https://github.com/ccch1mneyyy/dsh-working-activity) - Live status line for model activity and tools.
- [dsh-notification](https://github.com/omdsh-dev/dsh-notification) - Desktop notifications for completed turns with outcome and keyword controls.
- [dsh-session-notification](https://github.com/dingyi222666/dsh-session-notification) - Browser and prompt notifications for four session states.
- [dsh-bell-notify](https://github.com/Laplace-bit/dsh-bell-notify) - Per-lifecycle-event chimes for DSH (startup, tool call, command, approval wait, turn complete, idle) synthesized live with Web Audio — zero audio files — plus a breathing status dot; declarable via a `dsh.bundle` manifest with a Cordis patch.
- [dsh-deeplink](https://github.com/qyw233/dsh-deeplink) - Open a specified session or workspace directly from a Web UI URL.
- [dsh-gta6](https://github.com/manyuemeiquqi/dsh-gta6) - Vice City theme for DSH Web 0.2.x built on the official GTA VI key art: a wanted-level meter driven by session run state, tool-call rows coloured by activity, and a sidebar panel showing the live session title, token usage, model and reasoning level.
- [dsh-navbar](https://github.com/vlln/dsh-navbar) - Right-edge conversation-node navigation.
- [dsh-task-status](https://github.com/vlln/dsh-task-status) - Background task progress and live-output status bar.
- [dsh-spotlight](https://github.com/0xsline/dsh-spotlight) - Keyboard-first command palette for DSH Web.
- [dsh-smooth-stream](https://github.com/Laplace-bit/dsh-smooth-stream) - Fluid streaming rendering and smooth scrolling for the DeepSeek Harness Web UI; tested with DSH 0.1.0-rc.6.
- [dsh-sticky-disclosure](https://github.com/Han-1413141/dsh-sticky-disclosure) - One-click collapse of every expanded section in the Web UI (Think rows, tool cards) with a live count and a customizable hotkey. Compatible with DSH 0.1.0-rc.6.
- [dsh-temp-note](https://github.com/GuihaiHU/dsh-temp-note) - A temp note in the DSH Web right sidebar, scoped to the session, the workspace, or globally, with browser-local autosave, one-click copy, and one-click LLM polish through the configured default model; verified against DSH 0.2.1-rc.2.
- [dsh-paste-input](https://github.com/lhh010/dsh-paste-input) - Clipboard paste, drag-and-drop, and file-picker enhancements.
- [dsh-input-history](https://github.com/lhh010/dsh-input-history) - Terminal-style input history navigation.
- [dsh-ui-progress](https://github.com/lhh010/dsh-ui-progress) - Session progress, generation speed, interruption, and todo indicators.
- [Open Sea Skin](https://github.com/d-dev0101/open-sea-skin) - Local-only WebGPU ocean skin with wave, daylight, glass-opacity, and day-cycle controls. Compatible with DSH Web 0.1.0-rc.6.

- [dsh-settings-ui](https://github.com/weibaohui/dsh-settings-ui) - Settings-window customization for the DSH Web UI: preset or custom window sizes, fullscreen, background transparency, and theme, solid-color, or image backgrounds, with a floating-ball quick access; light and dark themes store separate colors; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-settings-ui`).
- [user-management](https://github.com/weibaohui/user-management) - Login gate for the dsh web UI: unauthenticated visitors get a login/register page and the first registrant becomes admin; includes user and role management plus login and access audit logs; installs via the `dsh.bundle` manifest (npm `@weibaohui/user-management`).
- [dsh-composer-history](https://github.com/PerryLink/dsh-composer-history) - Terminal-style input history for the web composer: edge-first arrow-key recall with exact draft/caret restore, browser-local persisted history, Ctrl+R reverse search, and sliding-context awareness; 0.5.0 adds a smart input layer — cross-session snippets (/save, /load), prompt templates with variables, reuse insights, and compaction-summary highlighting. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-output-styles](https://github.com/PerryLink/dsh-output-styles) - Runtime-switchable model output styles with Claude Code outputStyles parity, plus the output.render.* presentation protocol: a /style command, per-session persistence, systemPrompt injection, six built-in styles, a web picker, and a renderer registry with per-session/per-tool rules and /export. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-sidebar-tidy](https://github.com/weibaohui/dsh-sidebar-tidy) - Sidebar tidy: when plugins pile up, the rows under 'New session' get crowded with panel and plugin entries. This plugin folds them all — global panel rows, plugin-injected entry rows (own and third-party alike), and bottom entries — into a single menu button whose secondary menu triggers each entry exactly as before; keep any entry permanently visible with a name whitelist, and the button turns into an icon when the sidebar collapses to a narrow rail. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-sidebar-tidy`).

- [dsh-phone-inbox](https://github.com/PerryLink/dsh-phone-inbox) - Lists the attachments the current session actually received through the WeChat bridge and adopts one into the workspace on demand. Its documented `auto` write path can fall back to direct Node filesystem writes after the host fs service refuses; select the `fs` channel to require host fs sandbox enforcement. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-community-bench](https://github.com/PerryLink/dsh-community-bench) - Adds a Community Bench tab that reads the public task-conditioned registry and shows the same score everyone sees; it does not compute a local score. Declares compatibility with DSH 0.2.1-0 to 0.3.0.
- [dsh-mindmap-live](https://github.com/SSShooter/dsh-mindmap-live) - Adds a live, bidirectional mind map to DSH Web built on Mind Elixir: the agent and the user edit the same tree in real time in a docked panel or fullscreen, with PNG export and open-in-desktop. Declares a dsh.bundle manifest; peer dependencies declare @deepseek-ai/dsh-client-runtime ^0.1.1-rc.2.
- [dsh-model-picker](https://github.com/chstd/dsh-model-picker) - Replaces the stock composer model control with one panel for provider, model and reasoning effort, plus a search field that matches model names across every provider. Registers the `conversation.input.model` slot from its client bundle and ships a `dsh.bundle` patch; verified against DSH 0.2.2-rc.1.
- [dsh-audio-reactive](https://github.com/ppy-web/dsh-audio-reactive) - Audio-reactive visual background theme for DSH Web and Desktop powered by audioMotion-analyzer, driven by streaming TTS, dsh-music-panel, voice dictation, microphone, browser audio sharing, or opt-in Windows WASAPI loopback capture (localhost/authenticated-only), with 17 presets, JSON preset import/export, and an idle immersive overlay. Ships a `dsh.bundle` patch and injects `@deepseek-ai/dsh-client-ui-layout` and `@deepseek-ai/dsh-client-ui-settings`; declares compatibility with DSH `>=0.2.1-rc.5 <0.3.0-0` and verified against DSH 0.2.2-rc.5.

## Developer Tooling

- [dsh-har-triage](https://github.com/po-et/dsh-har-triage) - Offline HAR diagnostics tool and CLI that produce workspace-local HTML and JSON reports with endpoint aliases, timings, and status signals; reports omit request URLs, headers, query values, and bodies.
- [dsh-compat-guardian](https://github.com/Han-1413141/dsh-compat-guardian) - Detect DSH plugin conflicts and loading failures, quarantine affected bundles and recover them, with offline startup rescue. Compatible with DSH 0.2.0-rc.2.
- [dsh-llm-verifier](https://github.com/Web0926/dsh-llm-verifier) - Approval-gated best-of-3/5 coding-agent orchestration: isolated Git worktrees, host validation commands, an LLM verifier, and a separate winner-apply step with credential and process-output safeguards.
- [DeepSeek Harness Brain](https://github.com/AgriciDaniel/deepseek-harness-brain) - Source-cited learning and development resource with a plain-English guide, Obsidian knowledge base, assistant skill, and portability guidance; reviewed against a pinned upstream DSH commit.
- [dsh-fail-logger](https://github.com/Areium/dsh-fail-logger) - Deduplicates failed native, Code Mode, and inline tool calls into a locally maintained skill section; supported secret patterns are redacted before persistence.
- [dsh-pnpm-build-control](https://github.com/Han-1413141/dsh-pnpm-build-control) - Control pnpm build-script approval across DSH profiles from Add Plugin, and repair same-Git-URL updates on DSH 0.2.0-rc.2. Compatible with DSH 0.2.0-rc.2.
- [dsh-reviewer-bot](https://github.com/chaojixinren/dsh-reviewer-bot) - Configurable DSH-native code-review bundle for GitHub and GitLab, with fail-closed write mode and local replay support.
- [dsh-auto-mode](https://github.com/NanmiCoder/dsh-auto-mode) - Fail-closed automatic-permission policy with protected-path and credential checks, plus redacted classifier fallback for ambiguous tool calls.
- [Code2Skill](https://github.com/leechen298/Code2Skill) - DSH bundle of three skills that generate and review Function, MCP, and Agent Skill packages from authorized source code (version-pinned at v1.1.3).
- [dsh-plugin-skills](https://github.com/omdsh-dev/dsh-plugin-skills) - Agent skills for scaffolding and testing DSH plugins.
- [dsh-plugin-dev](https://github.com/omdsh-dev/dsh-plugin-dev) - Practical plugin-development notes on Cordis, TypeScript, Windows junctions, and sessions.
- [dsh-plugin-check](https://github.com/omdsh-dev/dsh-plugin-check) - Read-only plugin repository health checks for manifests, patches, and build pitfalls.
- [dsh-skill-starter](https://github.com/ymck-x/dsh-skill-starter) - Skill manager with 6 built-in skills and a 20-skill Chinese engineering pack (requirements grilling, ticketing, TDD, two-axis code review, retro); registers a `ctx.skills` provider and a settings panel, and never overwrites files you edited on upgrade. Verified against the DSH developer preview (2026-10).
- [echocat-skill-panel-3.0](https://github.com/VDERR/dsh-echocat-skill-panel) - Per-turn DSH skill-use audit and in-app manager. Its authenticated, opt-in panel can install, update, rename, and uninstall skills with staged writes and backups; optional release checks contact npm and GitHub only on user action.
- [dsh-burnmap](https://github.com/Darvinini-Xray/dsh-burnmap) - Standalone offline analyzer for DSH time and estimated costs by task, with retry waits linked to session events. Tested with DSH 0.3.0-rc.4 logs.
- [dsh-cert-mcp](https://github.com/PerryLink/dsh-cert-mcp) - Read-only DSH tool bundle and MCP server for looking up public plugin-certification grades, snapshots, and supporting evidence; installs via the `dsh.bundle` manifest (npm `dsh-cert-mcp`).
- [dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) - Plugin-development knowledge base as an on-demand agent skill plus the `dsh-plugin-dev` CLI toolchain; installs via the `dsh.bundle` manifest (npm `dsh-plugin-guide`), maintained on the dsh-v0.1.5-rc.2 host line.
- [dsh-plugin-upgrade-015](https://github.com/PerryLink/dsh-plugin-upgrade-015) - Merged, version-locked plugin upgrade corridor (0.1.3-alpha.1 → 0.1.5-rc.1 as two closed legs): an evidence-bound version card plus a zero-dependency 20-seam scanner; installs via the `dsh.bundle` manifest (npm `dsh-plugin-upgrade-015`) with an npx scan CLI.
- [dsh-test-drive](https://github.com/PerryLink/dsh-test-drive) - Isolated install-smoke-uninstall test drives for DSH plugins in a throwaway DSH_HOME, emitting structured dsh-test-drive/v1 pass/fail matrices; installs via the `dsh.bundle` manifest (npm `dsh-test-drive`), maintained on the dsh-v0.1.5-rc.2 host line.
- [dsh-security-audit](https://github.com/omdsh-dev/dsh-security-audit) - Read-only local audit of configuration, plugin provenance, sessions, and network exposure.
- [dsh-scout](https://github.com/omdsh-dev/dsh-scout) - Read-only environment discovery: software, resources, ports, services, hardware, and workspace.
- [dsh-super-pm](https://github.com/Lohaslee/dsh-super-pm) - Product-thinking companion for DeepSeek Harness: clarifies negative boundaries first, separates facts from assumptions, routes through seven product lenses, and persists confirmed decisions to project memory.
- [dsh-bash-rtk](https://github.com/DeepTrial/dsh-bash-rtk) - Routes eligible bash commands through rtk (Rust Token Killer) inside the DSH bash executor to compress tool output and save tokens; safe passthrough when rtk is absent.
- [dsh-bash-encoding](https://github.com/lhh010/dsh-bash-encoding) - Better decoding for UTF-16LE, UTF-8, GBK, and other Bash output encodings.
- [dsh-tool-approval](https://github.com/ilharp/dsh-tool-approval) - Manual/ask-mode approval for DSH tools.
- [dsh-verify](https://github.com/263311487-ux/dsh-verify) - Independent browser acceptance testing for agent deliverables (CLI + MCP + DSH plugin). Runs real browsers against the built app and returns PASS/FAIL with screenshot evidence. DSH: `dsh plugin --profile <name> add dsh-verify` registers the dsh_verify tool (npm 0.9.3+).
- [skills-management](https://github.com/weibaohui/skills-management) - Skill marketplace and manager: manage skills from all local coding agents (10+ executors, incl. Claude Code and Codex) in one page and import them into the DSH skill library; built-in market of 6600+ skills, per-skill token-overhead stats, and model visibility control; installs via the `dsh.bundle` manifest (npm `@weibaohui/skills-management`).
- [dsh-git-server](https://github.com/weibaohui/dsh-git-server) - Git server: embeds ts-gogs (a TypeScript reimplementation of Gogs) and serves a full Git service on its own port — HTTP clone/push, web UI, issues/PRs/wiki — reusing user-management credentials, start/stop from the settings page.; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-git-server`).
- [dsh-sync](https://github.com/weibaohui/dsh-sync) - Multi-machine sync for DSH skills, sessions, settings and plugin manifests through a user-configured private Git repository, with optional WebDAV/local-folder backups and AI conflict alignment; installs via `dsh.bundle` (npm `@weibaohui/dsh-sync`). Backup, union and overwrite strategies have different effects: remote-authoritative mode can overwrite local files and propagate deletions. Synced settings or sessions may contain plaintext secrets; review selected data and destination access before enabling sync.
- [dsh-fde-tools](https://github.com/weibaohui/dsh-fde-tools) - FDE toolbox bundle: installing this one plugin pulls in a curated set of common dsh plugins (git server, WebDAV mount, knowledge base, scheduled tasks, auto-resume, UI tweaks, auto-retrospection, file manager, smart titles, task board, plugin market, context trimmer, IM bridge, sidebar enhancements), with a panel showing install status and one-click gap-filling.; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-fde-tools`).
- [dsh-data-quality](https://github.com/PerryLink/dsh-data-quality) - Data quality checking for DeepSeek Harness — profiling, cleaning, and verification pipelines with structured reports. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-lsp-actions](https://github.com/PerryLink/dsh-lsp-actions) - LSP action surface for DSH: diagnostics, formatting, completion, code actions, symbols, signature help, inlay hints and rename, all backed by real language servers. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-plugin-doctor](https://github.com/PerryLink/dsh-plugin-doctor) - Zero-dependency static and sandbox smoke detector for DSH plugins: package-structure gates, cordis contract scans, keyless headless smoke, and ecosystem-listing checks. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-plugin-kit](https://github.com/PerryLink/dsh-plugin-kit) - Shared toolkit for authoring DeepSeek Harness plugins, published as @perrylink/dsh-plugin-kit: a pluggable provider registry seam, fail-closed approval and session-event gates, shared sanitize/pricing/judge modules and a new-plugin skeleton. Declares compatibility with DSH 0.1.6-alpha.2.
- [WhaleTrace](https://github.com/Darvinini-Xray/dsh-whale-trace) - Adds a diagnostics tab to the Plugins page to review plugin state changes and compare startup logs locally. Compatible with DSH 0.3.0-rc.4.
- [dsh-plugin-upgrade](https://github.com/PerryLink/dsh-plugin-upgrade) - Plugin-author upgrade skill for DeepSeek Harness: one package carrying a corridor index, which detects the caller peer band and routes to the closed corridor card that matches it (0.1.3-alpha.1 -> 0.1.5-rc.1 as legs A+B, 0.1.5-rc.2 -> 0.1.6-alpha.2 as leg C), plus a zero-dependency seam scanner shipped as a bundle skill and an npx CLI. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-score](https://github.com/PerryLink/dsh-score) - Multi-dimensional quality scoring for DeepSeek Harness plugins that scores a repo or npm package across install success, maintenance activity, documentation completeness, security scan, and protocol compliance using real CLI evidence, and produces a JSON or Markdown leaderboard report. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-skill-pack-security](https://github.com/PerryLink/dsh-skill-pack-security) - Security-audit methodology skill pack plus the plugin_vet supply-chain gate: eight agent skills (secret scan, dependency audit, supply-chain review, prompt-injection review, audit orchestration, threat modeling, vuln intel, incident response) in Chinese and English editions, with an npm provider bundle that mounts the skills and registers the automated plugin_vet pre-install scanner. Declares compatibility with DSH 0.1.6-alpha.2.
- [PBFuzz](https://github.com/sgzeng/pbfuzz) - Directed fuzzing driven by an LLM agent: from a target repository and a bug (CVE description, patch, crash trace, or `file:line`), it runs a PLAN, IMPLEMENT, EXECUTE, REFLECT loop in which the model writes Python input generators, until an input triggers the campaign's stderr-pattern oracle or the campaign stops; installs from npm with `dsh plugin --profile web add @pbfuzz/dsh-pbfuzz` (the package bundles its Python engine, which needs Python >= 3.11), with an optional `@pbfuzz/dsh-kanalyzer` plugin for C/C++ reachability analysis. Declares compatibility with DSH 0.2.0-rc.2 (peer range `>=0.2.0-rc.2 <0.3.0`).
- [skyjjgw/dsh-version-guard](https://github.com/skyjjgw/dsh-version-guard) - Snapshots plugin versions and profile configuration, with an independent recovery page to restore a known-good configuration when DSH cannot start. DSH Web/Cordis integration; compatibility with a specific host version is unverified.
- [dsh-ctx-budget](https://github.com/LUgABeEEE/dsh-ctx-budget) - Python 3.10+ CLI for auditing DSH rules, memory, skills, tool surface, sessions and knowledge-base size, checking capability-map paths, and estimating static context from session logs. Its `dsh.bundle.patch` also registers four read-only Host tools backed by the bundled CLI; write-capable skill and memory commands remain manual, require `--apply`, and make backups. The author reports testing the CLI against a DSH 0.2.1-rc.2 home; bundle runtime compatibility is not independently verified.


- [dsh-param-repair](https://github.com/PerryLink/dsh-param-repair) - Maps 13 canonical request parameters to the real field names of 11 vendors and deterministically repairs broken JSON in successful tool results to pass schema validation; host-side only, with no fabricated data.
- [dsh-codemod](https://github.com/PerryLink/dsh-codemod) - Migration codemods for DeepSeek Harness plugin APIs.
- [dsh-clinic](https://github.com/PerryLink/dsh-clinic) - Diagnostics, recovery, and readiness checks for DeepSeek Harness plugins.
- [dsh-primer](https://github.com/PerryLink/dsh-primer) - A practical primer for building DeepSeek Harness plugins.
- [dsh-scaffold](https://github.com/PerryLink/dsh-scaffold) - Shared scaffold and contracts for the PerryLink DSH plugin family.
- [dsh-policy-ledger](https://github.com/PerryLink/dsh-policy-ledger) - Read-only install doctor: capability snapshot, tarball assert and install diagnosis. Install-only companion to dsh-plugin-doctor (tarball/install-log diagnosis).
- [dsh-rulefile-check](https://github.com/PerryLink/dsh-rulefile-check) - Check a rule pack line by line — unique rule ids, complete basis fields, real excerpt length, link-shaped sources and severity ceilings — and get back what is inconsistent, where, and what to fix.
- [dsh-eval-pack](https://github.com/PerryLink/dsh-eval-pack) - Compare a small eval pack case by case with exact JSON equality and get the pass rate, the failing ids, and pass@k on the spot.

## Utilities

- [dsh-deepseek-pricing](https://github.com/ybbms777/dsh-deepseek-pricing) - A local `deepseek_pricing_tier` tool that reports Beijing-time DeepSeek peak/off-peak billing windows, next switch, and its bundled rate-card data. It uses no API key or runtime network calls.
- [dsh-archive-cleanup](https://github.com/DengBr/dsh-archive-cleanup) - Lists archived sessions and provides a user-confirmed, destructive purge with dry-run preview. It checks archive membership and filesystem-root containment before removing session artifacts and projection caches.
- [dsh-toolkit](https://github.com/omdsh-dev/dsh-toolkit) - Zero-dependency collection for time, encoding, JSON, calculation, CSV, regex, Markdown, diff, statistics, and schema tools.
- [dsh-tool-time](https://github.com/omdsh-dev/dsh-tool-time) - ISO 8601, IANA timezone, UTC-calendar, and duration utilities.
- [dsh-tool-json](https://github.com/omdsh-dev/dsh-tool-json) - Zero-dependency JMESPath-subset JSON querying.
- [dsh-tool-schema](https://github.com/omdsh-dev/dsh-tool-schema) - JSON Schema validation, path inspection, explanations, and normalization.
- [dsh-tool-regex](https://github.com/omdsh-dev/dsh-tool-regex) - Safe regex testing, extraction, replacement, and static explanation.
- [dsh-tool-csv](https://github.com/omdsh-dev/dsh-tool-csv) - RFC 4180 parsing, querying, statistics, and conversion.
- [dsh-tool-markdown](https://github.com/omdsh-dev/dsh-tool-markdown) - HTML/Markdown conversion, GFM table normalization, and table-of-contents generation.
- [dsh-tool-diff](https://github.com/omdsh-dev/dsh-tool-diff) - Structured text, JSON, CSV, and Markdown comparisons.
- [dsh-tool-stat](https://github.com/omdsh-dev/dsh-tool-stat) - Descriptive statistics, percentiles, distributions, and correlation.
- [dsh-tool-calculator](https://github.com/omdsh-dev/dsh-tool-calculator) - Safe mathematical-expression evaluator.
- [dsh-tool-encoding](https://github.com/omdsh-dev/dsh-tool-encoding) - Base64, URL, hex, hash, and UUID utilities.
- [dsh-file-share](https://github.com/weibaohui/dsh-file-share) - Session workspace file manager: adds a "Files" tab to the conversation area to browse the current session workspace directory tree and manage it in place (upload, download, mkdir, rename, delete, search), with files mentionable into the composer for the agent to process.; installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-file-share`).
- [dsh-local-ai](https://github.com/PerryLink/dsh-local-ai) - Ollama provider for DeepSeek Harness with model management, health checks, rule-based local routing, and cloud fallback. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-mask](https://github.com/PerryLink/dsh-mask) - PII masking for DeepSeek Harness — anonymizes names, phones, emails, ids, and keys before requests and restores them at the display layer, keeping plaintext out of session logs. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-translate](https://github.com/PerryLink/dsh-translate) - Tool-output repair layer for DeepSeek Harness — JSON schema enforcement, parameter mapping, and JSON repair for tool calls. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-locator](https://github.com/PerryLink/dsh-locator) - Whole-disk file-name search for DeepSeek Harness without Everything: a self-built cross-platform index, agent tools and a Web search panel; the engine is a prebuilt Go binary shipped for six platforms and the plugin makes no network requests.

## Creative & Personal

- [dsh-toy](https://github.com/c3ll256/dsh-toy) - Control compatible personal devices through Intiface or MonsterParty; the optional Intiface helper downloads a pinned, SHA-256-verified upstream engine when absent.
- [dsh-annotation](https://github.com/omdsh-dev/dsh-annotation) - Select text, attach annotations, and send structured feedback with a message.
- [dsh-prompt-studio](https://github.com/Moeblack/dsh-prompt-studio) - Edit user and system-prompt sections with live preview.
- [dsh-ui-whale](https://github.com/lhh010/dsh-ui-whale) - Animated pixel-whale companion for the Web UI.
- [whale-girl](https://github.com/vlln/whale-girl) - Config-installable desktop-pet repository plugin.
- [dsh-pet-corner](https://github.com/omdsh-dev/dsh-pet-corner) - Floating pet, image proxy, favorites, and plugin-owned settings.
- [dsh-fun-weather](https://github.com/omdsh-dev/dsh-fun-weather) - Open-Meteo weather tab and weather-following themes.
- [dsh-fun-ticker](https://github.com/omdsh-dev/dsh-fun-ticker) - Configurable crypto, FX, A-share, index, and stock ticker.
- [dsh-fun-typewriter](https://github.com/omdsh-dev/dsh-fun-typewriter) - WebAudio typing ambience with plugin settings.
- [dsh-fund-research](https://github.com/PerryLink/dsh-fund-research) - Deterministic research reports for Chinese public mutual funds built from public-source data (Tiantian Fund and Eastmoney), pure-function metrics (performance decomposition, holdings penetration, style attribution, manager profile), and versioned reports with a per-number snapshot traceability appendix. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-industry-research](https://github.com/PerryLink/dsh-industry-research) - Deterministic industry research reports for DeepSeek Harness — company and industry research flows produce structured, verifiable reports from staged evidence. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-research-report](https://github.com/PerryLink/dsh-research-report) - Verifiable research-report engine for DeepSeek Harness with a content-addressed evidence ledger, versioned sealed reports where every claim carries a verification verdict and the manifest hash seals the directory, and retrieval orchestration that reuses the ctx.web and ctx.jobs seams. Declares compatibility with DSH 0.1.6-alpha.2.
- [dsh-thesis-trail](https://github.com/UncertaintyDeterminesYou4ndMe/dsh-thesis-trail/tree/a1f7f2f5a96ac3be2972b95ceaaceb02588a8d61) - Tracks investment theses and what would disprove them in the DSH Web/Desktop sidebar. Optional scheduled research sends relevant thesis context to the DeepSeek API and can incur charges. The author reports testing on DSH `0.2.2-rc.3`; declares `>=0.2.2-rc.1 <0.3.0-0`.
- [dsh-matrix](https://github.com/weibaohui/dsh-matrix) - Matrix digital rain: drapes the chat window in the classic green character rain — cascading columns with incandescent white heads and green tails, streaming the tokens the agent is generating into the rain in real time; opacity, speed, density, font size and colors are all adjustable, and rain intensity follows agent activity. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-matrix`).

- [dsh-fireworks](https://github.com/weibaohui/dsh-fireworks) - Fireworks celebration engine: floats fireworks above the chat window while the agent codes; welcome, per-turn, tool-spark, milestone, finish and failure events each draw from their own fireworks card group with random variants, and token usage decides firework size, height and splendour. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-fireworks`).

- [dsh-kite](https://github.com/weibaohui/dsh-kite) - Kite-flying engine: while the agent codes, an animated kite drifts and sways in the wind on screen, tethered to the bottom edge of the window — the busier the agent, the denser the events and the higher it flies; ships a Weifang-style framework card deck (sand-swallow, goldfish, butterfly, bagua, dragon-head and more, hard-wing / soft-wing / flat / dimensional frames), with shape x pattern x colors all swappable data configs, and supports pasting user images onto the kite face with real-time affine transforms as the kite banks. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-kite`).

- [dsh-ambient](https://github.com/weibaohui/dsh-ambient) - White noise player: lays a layer of background sound (rain, streams, campfire, café…) while AI codes, helping you enter flow, stay focused and think efficiently, so you write code fast and well. Supports multiple playback modes (sequential / shuffle / single-loop / intermittent) and AI automatic background music download. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-ambient`).

- [dsh-gaokao](https://github.com/weibaohui/dsh-gaokao) - Gaokao countdown blackboard: desktop blackboard widget counting down days to the gaokao (double-click to collapse into a slim bar), with random knowledge-card quizzes while the agent works; open Markdown knowledge-card framework, drop .md files under subject/category folders to auto-load. Installs via the `dsh.bundle` manifest (npm `@weibaohui/dsh-gaokao`).
## Games & Play

- [dsh-minigames](https://github.com/lhh010/dsh-minigames) - An offline DSH Web side panel with 18 mini-games, including Dino, Tetris, Tanks, Gomoku, and Minesweeper.


## Launchers & Clients

- [dsh-launcher](https://github.com/Ruler4396/dsh-launcher) - Lightweight Windows autostart launcher with a minimal WebView2 window.
- [dsh-launcher](https://github.com/SnowCrescenter-tech/dsh-launcher) - Portable Windows one-click launcher without a Node.js setup.
- [DSHgo](https://github.com/Asuta/DSHgo) - Windows desktop launcher and profile manager.
- [dsh-desktop](https://github.com/bruc3van/dsh-desktop) - Electron desktop client with workspace, session-sharing, remote, and tray support.
- [dsh-web-desktop](https://github.com/ningbonb/dsh-web-desktop) - Electron launcher that reuses an existing DSH Web profile, including its plugins, sessions, and settings; verified with DSH 0.1.1-rc.2.
- [orbis](https://github.com/icodesign/orbis) - Mobile remote-control client for DeepSeek Harness.
- [oh-dsh-desktop](https://github.com/hust-open-atom-club/oh-dsh) - Extensible macOS workbench with native PTY, workspace tools, and isolated preview marketplace.

## Ecosystem Indexes

These are community indexes rather than individual plugins; use them as secondary discovery sources and verify entries yourself.

- [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) - Community-curated DSH plugin list.
- [awesome-dsh-plugin](https://github.com/bruc3van/awesome-dsh-plugin) - Bilingual DSH plugin index.
- [awesome-DSH-plugin](https://github.com/Alex-Yanggg/awesome-DSH-plugin) - Curated DSH extensions and development resources.
- [awesome-deepseek-harness](https://github.com/Dominic789654/awesome-deepseek-harness) - DSH plugins, skills, MCP servers, orchestrators, and UIs.
- [dsh-suite](https://github.com/whyihaveyou/dsh-suite) - Bilingual directory with daily compatibility CI and a scaffold.
- [DSHPlugin.app](https://dshplugin.app/) - Independent DSH plugin directory with source-backed capability summaries, install information, repository activity, and security signals.
- [DSPlugin.app](https://dsplugin.app/) - Unofficial community DSH plugin directory/registry (Manifest/`dsh.bundle`).
- [oh-my-dsh](https://github.com/wangshunnn/oh-my-dsh) - DSH plugin collection.
- [oh-my-dsh](https://github.com/LaplaceYoung/oh-my-dsh) - Large DSH extension ecosystem catalog.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

To the extent possible under law, the maintainers have waived all copyright and related rights to this work under [CC0 1.0](LICENSE).
