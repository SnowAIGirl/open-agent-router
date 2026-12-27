<div align="center">

<img src="assets/logo.png" alt="Open Agent Router" width="480"/>

<br/>

# Open Agent Router

### One Control Plane for All Your AI Coding Agents.

**Smart model routing, automatic 429 failover, unified multi-agent sessions, Git diff review, DAG workflows, and remote orchestration — all running locally on a single port (`:26969`).**

<br/>

[![Version](https://img.shields.io/github/v/release/SnowAIGirl/open-agent-router?color=blue&label=version)](https://github.com/SnowAIGirl/open-agent-router/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)](https://github.com/SnowAIGirl/open-agent-router/releases)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-open--agent--router.com-blue)](https://www.open-agent-router.com)

<br/>

**English** · [简体中文](./README.zh-CN.md) · [한국어](./README.ko.md) · [Website](https://www.open-agent-router.com)

</div>

## ⚡ Why Open Agent Router?

| Capability | Native CLIs | Config Switchers | **Open Agent Router** |
| :--- | :---: | :---: | :---: |
| Multi-provider keypool & 429 auto-failover | ❌ | ⚠️ Manual switch | ✅ Automatic weighted rotation |
| Cross-protocol adapter (OpenAI ↔ Anthropic ↔ Gemini) | ❌ | ⚠️ Partial | ✅ Zero-config auto-conversion |
| Unified multi-agent session & history workbench | ❌ | ❌ | ✅ Live SSE stream + `⌘K` palette |
| Visual DAG Workflows + Human-in-the-loop approvals | ❌ | ❌ | ✅ Multi-step agent + shell + gates |
| Cross-agent shared memory & distillation | ❌ | ❌ | ✅ Quality-gated + ACL governance |
| Remote orchestration (HTTP API / MCP / WeChat) | ❌ | ❌ | ✅ Built-in REST, `oar mcp`, WeChat |
| 100% Local-first (SQLite, zero cloud lock-in) | ⚠️ | ✅ | ✅ Single binary + Tauri desktop |

## 📸 v1.0.0 Workbench Preview

<p align="center">
  <img src="assets/screenshot-workbench.png" alt="OAR v1.0.0 Bento Command Center" width="760"/>
</p>

| Agent Routing Cards (`cc-switch` style) | 3-Source Model Catalog (18,000+ Models) |
| :---: | :---: |
| <img src="assets/screenshot-agents.png" alt="OAR Agent Management" width="380"/> | <img src="assets/screenshot-models.png" alt="OAR Model Catalog" width="380"/> |

<p align="center">
  <img src="assets/screenshot-logs.png" alt="OAR Proxy & Module Logs" width="760"/>
</p>

## 📥 Download

| Platform | Binary | Desktop App |
|----------|--------|-------------|
| macOS ARM64 | [oar-darwin-arm64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.dmg](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |
| macOS x64 | [oar-darwin-x64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | — |
| Linux x64 | [oar-linux-x64](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.deb](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |
| Windows x64 | [oar-win-x64.exe](https://github.com/SnowAIGirl/open-agent-router/releases/latest) | [.msi](https://github.com/SnowAIGirl/open-agent-router/releases/latest) |

> Already installed? Run `oar update` to upgrade.

## 📊 At a Glance

| 12 Agents | 4 Protocols | 1 Port | 0 Cloud |
|-----------|-------------|--------|---------|

## ✨ Features

- **Lightweight & Local-first** — Single binary, ~50 MB. Runs entirely on localhost — zero cloud, zero telemetry. Your API keys never leave your machine.
- **Per-project Config, Once and Done** — Each project gets its own route. Configure once, switch groups or models from the UI without touching config files.
- **Group Auto-routing + Rate-limit Retry** — Model groups with weighted rotation, 429 cooldown, and automatic failover. When one model hits quota, OAR retries the next.
- **Mixed-provider Auto-switching** — Mix DeepSeek, OpenAI, Anthropic, and more in one group. When a provider fails, OAR auto-rotates — no manual intervention.
- **Automatic Model Mapping** — Agents send whatever model name they want; OAR automatically maps and routes requests across group models without manual alias tables.
- **OAR MCP Collaboration (`oar mcp`)** — Built-in MCP server (stdio & HTTP) enabling agents to discover and invoke other OAR-managed agents for cross-agent workflows.
- **IP Allowlist & Server Auth** — Trusted source ranges (`127.0.0.0/24`, `100.64.0.0/10`, `198.18.0.0/15`) need no credentials; any other source is denied and recorded by IP, and can be approved from the **访问控制** page. Non-trusted access signs in with an admin password; first run sets it, `oar passwd` resets it. No local/server mode switch.
- **Keypool + Protocol Auto-adapt** — Multiple API keys per provider with weighted rotation. Anthropic ↔ OpenAI ↔ Responses ↔ Gemini — auto-detected and converted.
- **Dashboard & Analytics** — Request counts, token usage, success rates — by model, project, agent, or account. Time-range aware with trend charts.
- **Shared Memory + Auto-distillation** — Chat history is distilled into durable memories behind a quality gate; cross-agent second-pass synthesis builds team consensus. Priority-ranked injection at session start and request time.
- **Memory ACL & Governance** — Per-memory visibility (public / role / private), agent-level opt-outs, feedback scoring, and retention eviction — with `oar memory` / `oar blackboard` CLI for scripting.
- **Kanban, Roles & Workspaces** — One-click dispatcher start; tasks auto-flow along the parent chain. Roles carry isolated memory subspaces and per-role group binding.
- **Unified Multi-Agent Sessions** — Browse, search, pin, and continue sessions across Claude Code, Codex, Antigravity (CLI & Desktop), Hermes, Kimi Code, DeepSeek Harness, and OpenClaw from one workbench, with cascading model + reasoning-effort selection, permission presets, `@` / `📎` file references, and server-side turn queuing.
- **One-Click Config Restore** — Bind any agent globally or per project, and restore its official config cleanly anytime from the UI or API.
- **WeChat Remote Bridge** — Chat with your local agents from WeChat with direct slash commands, natural-language switching, numeric quick-pick, `@agent` one-shot routing, reasoning control, live typing keepalive, and bidirectional file/image/archive attachments.
- **Internationalized UI** — English, 中文, 한국어.

## 🚀 Quick Start

```
bash <(curl -fsSL https://oar-down.snow-agent.com/install.sh)
```

```bash
# Add an account
oar account create --name my-deepseek --platform deepseek --base-url https://api.deepseek.com --key sk-xxx

# Sync models
oar account sync my-deepseek

# Check status
oar status

# See all supported agents
oar agent list
```

## 🤖 Agent Matrix

| Agent | Protocol | Base URL |
|-------|----------|----------|
| **Claude Code** | Anthropic Messages | `/agent/claude/v1/messages` or `/project/xxx/v1/messages` |
| **Claude Desktop** | Anthropic Messages | `/agent/claude-desktop/v1/messages` or `/project/xxx/v1/messages` |
| **OpenAI Codex** | Codex Responses | `/group/coding/v1/completions` or `/project/xxx/v1/completions` |
| **Hermes** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |
| **OpenClaw** | Custom | `/project/xxx/v1/chat/completions` |
| **Gemini CLI** | Google AI | `/project/xxx/v1/models` |
| **Antigravity CLI** | Gemini API | `/agent/antigravity` or `/p/xxx/antigravity` |
| **OpenCode** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |
| **Kimi Code** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |
| **Qwen Code** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |
| **GitHub Copilot CLI** | OpenAI Chat Completions | `/project/xxx/v1/chat/completions` |
| **DeepSeek Harness (`dsh`)** | Anthropic / OpenAI / Responses | `/agent/dsh` or `/project/xxx` |

### Antigravity CLI

Install `agy` and bind Antigravity CLI to a group, account, or model in OAR. Once the global config is generated, open a new Zsh or Bash terminal on macOS or Linux and run `agy`. In other macOS or Linux shells, run `~/.gemini/antigravity-oar/launch`. In Windows Command Prompt, run `"%USERPROFILE%\.gemini\antigravity-oar\launch.cmd"`.

For a project binding, run `oar open --agent antigravity` from the project directory or add `--project <name>`. Use `/model` inside the CLI to choose from the bound models. [Antigravity CLI model settings](https://antigravity.google/docs/settings/?tab=cli#custommodelsconfig-and-gcp)

## WeChat

Open **Settings → WeChat**, scan the QR code with your personal WeChat account, and confirm on your phone. The bot accepts direct messages from the account that bound it.

| Command / Shortcut | What it does |
| --- | --- |
| `/agent` | List available agents (`hermes`, `antigravity`/`agy`, `codex`, `claude`, `kimi`, `dsh`, `openclaw`) |
| `/agent <name>` | Switch agent (supports aliases like `agy`/`cc`/`oc`, fuzzy match, or replying with a list number) |
| `@agy <msg>` | One-shot switch to the named agent and send `<msg>` immediately |
| `/sessions` or `/session` | List up to 10 recent resumable sessions; reply with a bare number (e.g. `2`) to switch |
| `/resume <number \| title>` | Resume a session by list number or title |
| `/new` or `/session new` | Start a new session on the next message |
| `/model [name] [effort]` | List or switch models; picking a model prompts for reasoning effort (or pass `<name> <effort>` in one shot; any non-numeric reply keeps the current effort) |
| `/reasoning [level]` | List or switch reasoning effort (`auto`, `low`, `medium`, `high`, `xhigh`, `max`) by name, number, or natural language |
| `/title <name>` or `/rename <name>` | Rename the active session (synced across OAR `session_index`, WeChat, and native agent state where supported) |
| `/oar status` | Show current agent, model, reasoning effort, workspace, active session, and 24h usage |
| `/usage` | Show 24-hour request and token usage for the current agent |
| `/oar language [zh-CN\|en\|ko]` | View or switch WeChat reply language |
| `/help` or `/oar` | Show all commands and shortcuts |
| `停` / `stop` / `cancel` | Abort the currently running turn |

**Natural-Language Shortcuts** (anchored to short messages so normal prompts are never swallowed):
- **Switch / route agent:** `agy`, `codex`, `切换到 agy`, `换成 hermes 吧`, `switch to codex`, `让 codex 帮我查日志`
- **Switch / list model:** `有哪些模型`, `模型切到 opus`, `切换模型 gemini-4-neon`, `use model gpt-5`
- **Reasoning effort:** `当前推理强度`, `推理强度调高`, `推理强度设为 medium`, `把推理改成默认`, `reasoning high`
- **Status / usage / sessions:** `当前状态`, `你现在什么模型`, `status`, `今天用了多少`, `有哪些会话`, `开个新会话`, `帮助`
- **Numeric quick-pick:** After `/agent`, `/sessions`, `/model`, or `/reasoning`, reply with a bare number (`1`, `2`, `3`…) to select.

OAR remembers the active session separately per agent when you switch back and forth, and model/reasoning changes use **last-writer-wins** sync between OAR/WeChat and native agent state. All slash commands work directly without entering `/oar` mode first, and long-running turns automatically keep the WeChat typing indicator alive.

**Bidirectional Attachments:**
- **Incoming (WeChat → Agent):** Images, audio, video, documents (`.pdf`, `.docx`, `.xlsx`, etc.), and archives (`.zip`, etc.) are downloaded and AES-128-ECB decrypted into `<dataDir>/wechat-inbox/` with their local paths passed directly to the agent.
- **Outgoing (Agent → WeChat):** Agents can send any local file via `MEDIA:/abs/path` (or `FILE:` / `ATTACHMENT:`), local Markdown links/images (`![img](/path/to/chart.png)`, `[bundle.zip](file:///path/to/bundle.zip)`), or inline `data:<mime>;base64,...` URIs — OAR encrypts and uploads them as native WeChat image, video, or file messages.

Agent-native slash commands (such as Hermes `/status`, Codex `/status`, Claude Code `/compact` · `/context` · `/usage`, and OpenClaw `/status`) pass through directly to the active WeChat session. For agents without a native `/status` command, natural-language status queries fall back to `/oar status`.

## 🔄 How a Request Flows

```
Request inbound → Protocol detect → Model select → Protocol convert → Upstream forward
```

1. Agent hits `localhost:26969` with a project/agent/group/model route.
2. Path identifies protocol: `/v1/chat/completions` = OpenAI, `/v1/messages` = Anthropic.
3. Memory cache resolves project → agent → group → model with alias mapping.
4. If upstream protocol differs, OAR adapts automatically.
5. Keypool picks a key by weight; failure auto-switches. SSE streaming passes through.

## ⚙️ All Commands

| Category | Command | Description |
|----------|---------|-------------|
| **Service** | `oar start` | Start proxy service on port 26969 |
| | `oar stop` | Stop the service |
| | `oar restart` | Restart the service |
| | `oar status` | Show service status |
| **Accounts** | `oar account list` | List upstream accounts |
| | `oar account create` | Add a provider account |
| | `oar account sync <id>` | Sync models from provider |
| **Groups** | `oar group list` | List model groups |
| | `oar group create --name` | Create a group |
| | `oar group add-model` | Add model to group |
| **Agents** | `oar agent list` | List agents and their groups |
| | `oar agent set-group` | Set agent's default group |
| | `oar agent regenerate` | Regenerate agent config |
| **Projects** | `oar project create` | Create a project |
| | `oar project add-agent` | Bind agent to project |
| | `oar open` | Launch agent in project context |
| **Memory** | `oar memory list` | List memories (filter by type/scope/agent/tag/q) |
| | `oar memory get <id>` | View full memory entry |
| | `oar memory visible --agent` | Agent-visible memories (ACL-evaluated) |
| | `oar memory inject --agent` | Render shared context for injection |
| | `oar memory distill [--cross]` | Trigger first/cross distillation |
| **Blackboard** | `oar blackboard list` | Public shared memory feed |
| | `oar blackboard post` | Post a fact to the team blackboard |
| **Settings** | `oar settings list / set` | View/change settings |
| | `oar update check / apply` | Self-update |
| **MCP** | `oar mcp` | Start OAR MCP server for cross-agent collaboration |

> Append `--json` to any command for machine-readable output.

## Background Agent Runs

Pass `"async": true` when posting a message to `/api/sessions/:agent/messages` or `/api/sessions/:agent/:id/messages`. OAR returns a `runId` that you can poll at `GET /api/runs/:runId` for progress and the result. If you already know the session ID, use `GET /api/sessions/:agent/:id/state` for its latest recorded run or `GET /api/sessions/:agent/:id/runtime` for its currently observed activity.

Agents connected to OAR MCP can call `oar_run_session` with `async: true` and then check the result with `oar_get_run`. Include `sessionId` to continue an existing session. [OAR skill](skills/oar.md#async-turns-and-status)

## 🏗️ Architecture

```
oar                          Single binary, multiple modes
├── start                    Long-running proxy service (:26969)
├── update                   Self-update
├── status / account / ...   Management CLI

Core (TypeScript → Bun compile):
├── proxy/                   Request proxying + protocol conversion
├── server/                  HTTP server + admin API
├── config-manager/          Generate agent connection configs
├── service/                 Service management + auto-updater
├── db/                      SQLite config store
├── cache/                   In-memory route cache (zero SQLite on hot path)
└── i18n/                    Internationalization (en/zh-CN/ko)
```

## 📄 License

MIT

## 🙏 Credits

Inspired by [sub2api](https://github.com/Wei-Shaw/sub2api) and [cc-switch](https://github.com/farion1231/cc-switch).

## 💬 Community

- [Website](https://www.open-agent-router.com)
- [GitHub Issues](https://github.com/SnowAIGirl/open-agent-router/issues)
- [GitHub Discussions](https://github.com/SnowAIGirl/open-agent-router/discussions)
