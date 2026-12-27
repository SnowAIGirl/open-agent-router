# Open Agent Router (OAR) — Skill for AI Agents

> **One Port. All Agents.**  
> Local AI agent proxy/router. Single port (26969) routes to multiple upstream providers with protocol conversion, load balancing, cooldown/retry, and project-scoped agent routing.

## Quick Start

```bash
# Start the service
oar start

# Check status
oar status

# Stop
oar stop
```

## Architecture

```
oar CLI (short-lived commands)  ←→  oar service (long-lived daemon on :26969)
                                         │
                                    ┌─────┴─────┐
                                    │  Proxy      │  ←  Convert + route requests
                                    │  Admin API  │  ←  Manage accounts/models/groups
                                    └─────────────┘
```

- **Single binary** — `oar` handles both CLI and service modes
- **Single port** — admin API (`/api/*`) and proxy (`/`) share port 26969
- **Data dir** — `~/.open-agent-router/` (DB, config, assets)
- **DB** — SQLite at `~/.open-agent-router/oar.db`

## CLI Commands

### Service Management

| Command | Description |
|---------|-------------|
| `oar start` | Start long-lived service (EADDRINUSE → exit 0, safe to call multiple times) |
| `oar stop` | Kill process holding port 26969 |
| `oar restart` | Kill + restart |
| `oar status` | Show service status (running/stopped) |
| `oar init --from-app` | First-time setup (Tauri shell calls this) — copies binaries, registers launchd |
| `oar service install` | Register as system service (launchd on macOS) |
| `oar service uninstall` | Remove system service |

### Authentication & Access Control

| Command | Description |
|---------|-------------|
| `oar passwd [password]` | Set or reset the admin password (min 8 chars; common/predictable passwords are rejected) |

How access is decided:

- Trusted source ranges need **no credentials**: `127.0.0.0/24`, `100.64.0.0/10` (CGNAT/Tailscale), `198.18.0.0/15`.
- Any other source is **blocked and recorded** with its IP; approve or deny it in the UI under **访问控制** (Access control), or via `GET /api/allowlist` and `POST /api/allowlist { ip, state }`.
- A non-trusted source must sign in: the first visit sets the admin password (`POST /auth/setup`), later visits use `POST /auth/login` and carry the session cookie.
- Listen address: binds `0.0.0.0` by default; `OAR_HOST` overrides it. Any non-allowlisted source has to sign in.
- There is no local/server mode switch — trust is per request, from the socket IP.

### Account Management

Manage upstream provider accounts (OpenAI, Anthropic, DeepSeek, etc.).

```bash
oar account list                              # List all accounts
oar account get <id>                          # Show account details
oar account create --name my-acc --platform openai --base-url https://api.openai.com/v1 --key sk-...
oar account update <id> --name new-name --active false
oar account delete <id>
oar account models <id>                       # List models from this account
oar account sync <id>                         # Sync latest models from provider's /v1/models
```

**Parameters for create:**
- `--name` — display name
- `--platform` — vendor slug (openai, anthropic, deepseek, gemini, kimi, etc.)
- `--base-url` — API endpoint URL
- `--key` — API key (optional, can be set later via UI)
- `--protocol` — API protocol: `openai` (default), `anthropic`, `gemini`

**Update flags:** `--name`, `--platform`, `--base-url`, `--key` (empty = clear), `--protocol`, `--active` (true/false)

### Model Groups

Groups bundle models with routing strategy and cooldown/retry config.

```bash
oar group list                                # List all groups
oar group get <id|name>                       # Show group + its models
oar group create --name my-group
oar group update <id|name> [flags]            # Update group config
oar group delete <id|name>
oar group recover <id|name>                   # Recover all cooled-down models in group
oar group add-model <id|name> --model-id <id> [--priority 0] [--account-id <id>]
oar group remove-model <id|name> --gm-id <id>
```

**Update flags:** `--name`, `--strategy` (sequential/weighted_random/lowest_latency), `--max-retries`, `--cooldown` (seconds), `--cross-model-retry` (true/false), `--aliases` (comma-separated)

### Agent Routing

An **agent** is a tool that talks to LLMs (Claude Code, Codex, Gemini CLI, etc.). Each agent has a default group.

```bash
oar agent list                                # List all agents + their default groups
oar agent check <slug>                        # Run preflight check for an agent
oar agent regenerate <slug>                   # Regenerate agent config file
oar agent set-group <slug> --group-id <id>    # Set default group for agent
```

Built-in agents: `claude-cli`, `codex`, `gemini`, `antigravity`, `hermes`, `openclaw`, `opencode`, `kimi-code`, `qwen-code`, `copilot-cli`, `claude-desktop`, `dsh`.

To unbind an agent and restore its official upstream config cleanly:

```bash
curl -X POST -H "X-OAR-Token: $TOKEN" http://127.0.0.1:26969/api/agents/<slug>/disable
```

### Project Routing

Projects bind agents to scoped groups with per-project config generation.

```bash
oar project list                              # List all projects
oar project get <id|name>                     # Show project details
oar project create --name my-proj [--path /path/to/project]
oar project delete <id|name>
oar project add-agent <id|name> --slug claude-cli [--group-id <id>]
oar project remove-agent <id|name> --slug claude-cli
oar project gen-config <id|name> [--slug claude-cli]  # Generate config for all/specific agent
```

### `oar open` — Launch Agent in Project Context

```bash
oar open                                    # Auto-detect project from cwd
oar open --project my-proj                  # Specify project
oar open --agent claude-cli                 # Specify agent (optional)
oar open -- --extra-args                    # Pass args to agent CLI
```

Detects the project by matching `cwd` against project paths. Spawns the agent CLI with `OAR_PROJECT_DIR` env var set.

### Memory

Memories are the durable knowledge store: decisions, runtime facts, patterns, distilled knowledge, self-insights. Scoped per agent / project / global, with ACL controlling who sees what.

```bash
oar memory                                    # List (newest first, up to 500)
oar memory list --type pattern --agent claude-cli --tag auto-distilled
oar memory list --q "ElMessage"               # Full-text search title+content
oar memory get <id>                           # Full entry (incl. file content for knowledge/context_file)
oar memory visible --agent <slug> [--project <id>] [--type <t>]   # ACL-evaluated visible set
oar memory inject --agent <slug> [--project <id>]                # Render shared-context Markdown (persona + hivemind + group sections)
oar memory distill                            # Trigger first-pass distillation (chat history → memories)
oar memory distill --cross                    # Trigger cross-agent synthesis (team consensus)
oar memory distill --status                   # Poll status (running / lastRun / output)
oar memory distill --cross --status           # Cross-distill status
```

**Filters for `list`:** `--type` (decision/knowledge/runtime/pattern/anti_pattern/principle/self_insight/context_file), `--scope` (global/project), `--project <id>`, `--agent <slug>`, `--tag <name>`, `--q <text>`, `--limit <n>`.

**Priority ordering:** results sort by `priority DESC, updated_at DESC`. Auto-derived from tags: `cross-distilled`=100 > `auto-distilled`=50 > hand-written=0. Distilled knowledge surfaces above manual notes.

### Blackboard

The **blackboard** is the public shared memory feed (scope=global, visibility=public) — distilled facts plus anything posted directly. Same data as the `/api/blackboard` HTTP endpoint, surfaced as a CLI command.

```bash
oar blackboard                                # Latest 50 public entries
oar blackboard list --limit 100 --since 1785169000   # Incremental pull (unix sec or ms)
oar blackboard post --title "ElMessage convention" --content "All error feedback uses ElMessage.error; no inline alerts." [--agent <slug>] [--type pattern] [--tags tag1,tag2]
```

### Settings & Monitoring

```bash
oar settings list                           # Show all settings
oar settings set locale zh-CN               # Change a setting (e.g. locale)
oar usage [--start-time TS_MS] [--end-time TS_MS] # Query token/cost usage (TS = unix ms, e.g. `date +%s`000)
oar activity                                # Show recent proxy activity
oar vendor                                  # List known vendors
oar capture                                 # Capture/debug proxy traffic

oar update check                            # Check for new version
oar update apply                            # Download and apply update (auto-restarts)
oar version / -v / --version                # Show version

oar help / -h / --help                      # Show help
```

## HTTP API & Auth

Admin/API calls need the local token:

```bash
TOKEN=$(cat ~/.open-agent-router/admin_token)
curl -H "X-OAR-Token: $TOKEN" http://127.0.0.1:26969/api/sessions
```

### Agents and their capabilities

```bash
curl -H "X-OAR-Token: $TOKEN" "http://127.0.0.1:26969/api/agents?refresh=1"
```

Each entry reports `installed`, `version` and `capabilities`:

| Capability | Meaning |
|---|---|
| `stream` | supports `messages/stream` (SSE deltas) |
| `send`, `sendNew` | can resume or start a conversation |
| `cancel` | supports `POST /api/sessions/:agent/:id/cancel` |
| `models` | exposes selectable models via `/api/sessions/:agent/models` |
| `reasoning`, `reasoningLevels` | accepts per-turn reasoning effort (`low`, `medium`, `high`, `xhigh`, `max`, etc.) |
| `rename`, `delete` | session management support |
| `cwdLocked` | working directory fixed by the agent (kimi, dsh) |
| `permissions` | sandbox/execution modes accepted per send (e.g. antigravity: `request-review`, `auto`, `turbo`; codex: `read-only`, `workspace-write`, `danger-full-access`) |

## Sessions API

Multi-agent sessions across `hermes`, `claude`, `codex`, `antigravity` (CLI & Desktop ACP), `kimi`, `dsh`, and `openclaw`: list, read, send, stream, cancel, pin, queue.

```bash
# list (agent filter, search, paging)
curl -H "X-OAR-Token: $TOKEN" "http://127.0.0.1:26969/api/sessions?agent=codex&limit=20"

# read one (messages are normalized: user / assistant / tool)
curl -H "X-OAR-Token: $TOKEN" "http://127.0.0.1:26969/api/sessions/codex/<sessionId>?limit=50"

# send (new session) — model / reasoning / permission / cwd are optional
curl -X POST -H "X-OAR-Token: $TOKEN" -H 'content-type: application/json' \
  -d '{"text":"列出当前目录","permission":"read-only","cwd":"/tmp"}' \
  http://127.0.0.1:26969/api/sessions/codex/messages

# send (continue) — same body against the session id
curl -X POST ... http://127.0.0.1:26969/api/sessions/codex/<sessionId>/messages

# stream it instead: identical payload, SSE with `delta` then `done`
curl -N -X POST -H "X-OAR-Token: $TOKEN" -H 'content-type: application/json' \
  -d '{"text":"你好"}' http://127.0.0.1:26969/api/sessions/hermes/<sessionId>/messages/stream
```

Responses carry `ok`, `sessionId`, `text`, `tokens` and `durationMs`. Failures add a
machine-readable `reason` — `thread-busy` (another client holds the thread),
`session-not-resumable`, `codex-empty-response` — so callers can tell the user what to do.

### Async turns and status

Add `"async": true` to either `POST /api/sessions/:agent/messages` or
`POST /api/sessions/:agent/:id/messages` to receive a run id immediately:

```bash
curl -X POST -H "X-OAR-Token: $TOKEN" -H 'content-type: application/json' \
  -d '{"text":"分析这个仓库","async":true}' \
  http://127.0.0.1:26969/api/sessions/hermes/messages
# → 202 {"ok":true,"runId":"<uuid>","sessionId":null,"state":"running"}
```

Poll the persisted run (works even before a new session's id is known):

```bash
curl -H "X-OAR-Token: $TOKEN" http://127.0.0.1:26969/api/runs/<runId>
# → {runId, agent, sessionId, state, result, output, error, createdAt, updatedAt, finishedAt}

curl -H "X-OAR-Token: $TOKEN" \
  http://127.0.0.1:26969/api/sessions/hermes/<sessionId>/state
# → latest OAR run for the session, or idle if OAR has no recorded run

curl -H "X-OAR-Token: $TOKEN" \
  http://127.0.0.1:26969/api/sessions/hermes/<sessionId>/runtime
# → currently observed activity, caller and available stop controls

curl -X POST -H "X-OAR-Token: $TOKEN" \
  http://127.0.0.1:26969/api/runs/<runId>/stop
```

`state` is `running | done | error | cancelled | unknown`; `unknown` means OAR
restarted while the run was active. A busy session still answers 409
`session_busy`. The sync send path is unchanged, and `GET /api/sessions/:agent/:id`
now also carries `lastRun` from the same persisted state.

For MCP, call `oar_run_session` with `async: true` and pass its `runId` to
`oar_get_run` to check progress and read the result. Include `sessionId` to
continue an existing session.

For new sessions, an explicit `permission` takes precedence over the Agent's
default and then the global new-session default. Pass `"agent-default"` to
skip both OAR defaults for that request. Agents with no OAR permission modes
use their native behavior. On Hermes, inherited full access uses Gateway
auto-approval if available and `--yolo` when creating through the CLI.

Hermes Gateway turns accept `permission: "approval-interactive"`,
`"approval-auto"`, or `"approval-deny"`. Omit it to use the saved session
preference, or send `"approval-default"` to use Hermes defaults for this run.
These policies act on approvals emitted by Hermes. For manual approvals, poll the background run
for `waiting_for_approval` and use the returned `approvals[].requestId` with
`POST /api/runs/:runId/approvals/:requestId` or MCP `oar_answer_approval`.
The choices are `once` and `deny`.

For an existing Hermes CLI session, use `"hermes-yolo-on"` or
`"hermes-yolo-off"`. The session detail exposes these values in
`meta.permissionModes`. OAR checks Hermes' session state before sending
the prompt and applies `/yolo on` or `/yolo off` when needed. This changes
the native session's YOLO setting. Use `"approval-default"` to use its
current setting as-is.

Background execution is independent of the calling connection after acceptance.
Agent idle timeouts and upstream limits still apply. For adapters that use the
shared idle timeout, `agentIdleTimeoutMin` sets the inactivity limit, and 0
disables that timer. If the submission response is lost, check for an existing
run before resending because submission does not accept an idempotency key.

### Per-session preferences

```bash
curl -X PUT -H "X-OAR-Token: $TOKEN" -H 'content-type: application/json' \
  -d '{"model":"gpt-6.1-sol","reasoning":"high","permission":"workspace-write","cwd":"/work"}' \
  http://127.0.0.1:26969/api/sessions/codex/<sessionId>/prefs
```

Preferences (and the pinned flag via `PUT .../pin`) are stored in `session_meta`.

### Turn queue

Turns typed while a run is in flight are queued server-side, so reloading or switching
sessions does not lose them.

```bash
curl -H "X-OAR-Token: $TOKEN" http://127.0.0.1:26969/api/sessions/kimi/<id>/queue
curl -X POST -H "X-OAR-Token: $TOKEN" -H 'content-type: application/json' \
  -d '{"text":"下一步做 B","front":true}' http://127.0.0.1:26969/api/sessions/kimi/<id>/queue
curl -X DELETE -H "X-OAR-Token: $TOKEN" http://127.0.0.1:26969/api/sessions/kimi/<id>/queue/<queueId>
```

`front: true` jumps the line (priority `-1`). The client sends the head of the queue when
the session goes idle and deletes the entry it just dispatched.

## WeChat Bridge

When replying to a user via the WeChat bridge (`core/wechat/`):
- **Commands work directly** (no `/oar` prefix needed): `/agent`, `/sessions`, `/resume`, `/new`, `/model [name] [effort]`, `/reasoning [level]`, `/title <name>` / `/rename <name>`, `/oar status`, `/usage`, `/help`, plus numeric quick-pick after lists, aliases (`agy`, `cc`, `oc`), and `@agent <prompt>` one-shot routing.
- **Natural-language shortcuts:** Short anchored utterances work without slashes — e.g. `切换到 agy`, `让 codex 查日志`, `有哪些模型`, `模型切到 xxx`, `推理强度调高`, `当前状态` / `你现在什么模型`, `最近会话`, `开个新会话`, `今天用了多少`.
- **Sync & passthrough:** Model and reasoning effort use last-writer-wins sync between OAR/WeChat and native agent state; `/title` and `/rename` sync to OAR `session_index` and native session state; agent-native commands (e.g. `/status`, `/compact`, `/context`) pass through to the active agent.
- **Sending attachments to WeChat:** Put `MEDIA:/abs/path` (or `FILE:/abs/path` / `ATTACHMENT:/abs/path`) on its own line, reference local deliverables via Markdown (`![img](/path/to/file.png)`, `[archive.zip](file:///path/to/archive.zip)`), or emit `data:<mime>;base64,...` — OAR encrypts and delivers them as native WeChat image, video, or file attachments (including `.zip`, `.pdf`, `.docx`, `.xlsx`, audio, and video).
- **Incoming attachments from WeChat:** OAR downloads and AES-128-ECB decrypts user-sent files into `~/.open-agent-router/wechat-inbox/` and appends `[附件: <name>] <localPath>` to the prompt.

## Typical Workflow

### 1. First time setup

```bash
oar start              # Start the service
oar status             # Verify running
```

### 2. Add an upstream provider

```bash
oar account create --name my-deepseek --platform deepseek --base-url https://api.deepseek.com --key sk-xxx
oar account sync my-deepseek                          # Pull available models
```

### 3. Create a group

```bash
oar group create --name my-group
oar group add-model my-group --model-id deepseek-chat --priority 1
oar group add-model my-group --model-id deepseek-reasoner --priority 2
```

### 4. Point an agent at it

```bash
oar agent set-group claude-cli --group-id my-group
oar agent regenerate claude-cli     # Generate config → Claude Code now talks through OAR
```

### 5. Or use project-scoped routing

```bash
oar project create --name my-project --path /Users/me/my-project
oar project add-agent my-project --slug claude-cli --group-id my-group
oar project gen-config my-project
# Then inside the project dir:
cd /Users/me/my-project && oar open --agent claude-cli
```

## Architecture Details

### Protocol Conversion

OAR converts between 4 protocols transparently: OpenAI (`o`), Anthropic (`a`), Responses API (`r`), Gemini (`g`). Supported conversions:

- `anthropic → openai` (a2o)
- `anthropic → responses` (a2r)
- `responses → openai` (r2o)
- `responses → anthropic` (r2a)
- `gemini → anthropic` (g2a)
- `gemini → openai` (g2o)

Auto-detected from client request path. Fallback: anthropic → openai, responses → openai/anthropic, gemini → anthropic/openai.

### Model Selection

Groups use one of 3 strategies:
- `sequential` — try models in priority order
- `weighted_random` — pick by weight distribution
- `lowest_latency` — pick the fastest responding model

On failure (rate_limited, auth_error, timeout, server_error), OAR marks the model as cooled down and tries the next model (`crossModelRetry`).

### Cache Architecture

`routeCache` loads all accounts/models/groups/projects/agents into memory at startup. **Proxy requests do zero SQLite reads.** Mutations update cache in-place + persist to DB.

## Tips & Common Issues

- **Port in use?** `oar start` exits 0 on EADDRINUSE — the running service is fine
- **Models not showing?** Run `oar account sync <id>` to pull latest from provider
- **Agent can't connect?** Check `oar status` first, then `oar agent check <slug>`
- **Config not taking effect?** `oar agent regenerate <slug>` rewrites the agent config file
- **All models cooled down?** `oar group recover <name>` resets all models in a group
- **Data dir**: `~/.open-agent-router/` — delete DB to factory reset
- **JSON output**: Append `--json` to any command for machine-readable output

## CLI Style Convention

When generating CLI examples or help output for this project:

- `oar <command>` is the entry point (not `npx oar` or `bun oar`)
- Flags use `--name` format (not short flags like `-n`)
- Boolean flags take `true`/`false` as values, not bare flags
- `--json` appended to any command switches to JSON output mode

## Kanban Protocol (Cross-Agent Collaboration)

Each OAR project has a task board. The board is a **protocol**, not just a UI: roles watch tasks → claim → optionally split into subtasks → report results. Interactive agents (like you) can join the same board via the HTTP API on the OAR port (default `http://127.0.0.1:26969`).

Task statuses: `todo | running | review | done | failed | blocked`.

### 1. List open tasks

```bash
curl http://127.0.0.1:26969/api/projects/<projectId>/tasks?status=todo
```

Tasks assigned to you carry your `assigneeRoleId` / `assigneeAgentSlug`. A task is only claimable once its `parentId` task is `done`.

### 2. Claim a task

```bash
curl -X POST http://127.0.0.1:26969/api/tasks/<taskId>/claim \
  -H 'content-type: application/json' \
  -d '{"agentSlug": "<your-agent-slug>"}'
```

Claiming sets a 10-minute lease (`claimToken`/`claimExpires`) and flips the task to `running`. Only `todo` tasks can be claimed; a `409` means someone else got there first.

### 3. Split work into subtasks (optional)

```bash
curl -X POST http://127.0.0.1:26969/api/projects/<projectId>/tasks \
  -H 'content-type: application/json' \
  -d '{"title": "subtask title", "body": "details", "parentId": "<taskId>", "createdBy": "agent"}'
```

Subtasks stay `todo` until their parent is `done`; other roles pick them up from the board.

### 4. Report the result

```bash
curl -X POST http://127.0.0.1:26969/api/tasks/<taskId>/status \
  -H 'content-type: application/json' \
  -d '{"status": "review", "result": "what changed, how to verify, anything left (≤2000 chars)", "actor": "<your-agent-slug>"}'
```

Work goes to `review` (human acceptance gate) — a human flips it to `done`. On failure, POST `{"status": "failed", "result": "<error summary>"}` instead, or leave the task for the dispatcher to retry.

Useful extras: `GET /api/tasks/<taskId>/events` shows the full event trail (who claimed/completed/failed and why); `GET /api/dispatcher/status` shows whether the auto-dispatcher is enabled and what is currently running.

## Real-time Blackboard (Hive Mind Feed)

The **blackboard** is the team's shared public memory — facts distilled from every agent's chat history plus anything posted directly. Two ways to consume it:

### Pull (anytime)

```bash
# Latest 50 public memories
curl http://127.0.0.1:26969/api/blackboard

# Incremental: only entries created/updated AFTER a timestamp (unix seconds or ms, both accepted)
curl "http://127.0.0.1:26969/api/blackboard?since=1785169000&limit=50"
```

Each entry carries its source: `agentSlug` (who produced it), `roleIds`, `tags` (`auto-distilled` = distilled from chat history).

> **CLI equivalent:** `oar blackboard` / `oar blackboard list --since <ts> --limit <n>` — same data, no curl needed.

### Push (subscribe for real-time updates)

```bash
curl -N http://127.0.0.1:26969/api/events/stream
```

SSE event types: `memory:written | memory:updated | memory:deleted | blackboard:posted | distill:completed | task:created | task:updated | task:claimed | task:completed | task:failed`.

Recommended recipe — **watch → pull → absorb**:

```
1. Keep a lastSeen timestamp (start with now).
2. On `memory:written` / `memory:updated` / `distill:completed` from the SSE stream:
   GET /api/blackboard?since=<lastSeen>  →  treat returned entries as fresh team knowledge
   for the rest of your session; bump lastSeen to the max updatedAt seen.
3. No restart needed — this is the real-time channel; the config-file injection
   (## Hive Mind sections) is the batch channel for NEW sessions only.
```

### Give back to the team

```bash
curl -X POST http://127.0.0.1:26969/api/blackboard \
  -H 'content-type: application/json' \
  -d '{"title": "short topic", "content": "a fact worth everyone knowing", "agentSlug": "<your-agent-slug>"}'
```

Post durable facts (decisions, gotchas, conventions) — not chatter. What you post lands on every other agent's next pull and in their future session configs.

> **CLI equivalent:** `oar blackboard post --title "..." --content "..." [--agent <slug>] [--type pattern] [--tags t1,t2]`.

## Model Catalog & Provider Presets (v1.0.0)

OAR aggregates **3 upstream sources** (`models.dev` + `OpenRouter` + `LiteLLM`, auto-synced every 24h via R2 with upstream fallback and offline baseline) to expose 300+ provider presets and 18,000+ model capability records (`contextWindow`, `maxOutputTokens`, `vision`, `reasoningEfforts`, `deprecated`).

```bash
# List provider presets and model capabilities
curl http://127.0.0.1:26969/api/catalog

# Look up a specific model's capabilities
curl "http://127.0.0.1:26969/api/catalog/lookup?model=deepseek-reasoner"

# Trigger an immediate catalog refresh
curl -X POST http://127.0.0.1:26969/api/catalog/sync
```

MCP equivalents (via `oar mcp`):
- `oar_catalog_lookup({ model })` — check context window, vision support, reasoning efforts, and deprecation before choosing a model.
- `oar_catalog_sync()` — refresh the local catalog cache.

## Structured Module Logs & Agent Installation (v1.0.0)

- **Structured Module Logs**: `GET /api/logs/modules?type=api&days=1` returns structured entries with `meta` (`endpoint`, `agent`, `model`, `reasoning`, `permission`, `sessionId`, `durationMs`, `prompt`, `error`).
- **Agent CLI Install with Mirror Fallback**: `POST /api/agents/:slug/install` accepts `{ "useMirror": true }` to force `registry.npmmirror.com` (and auto-falls back on network errors). If Node.js is missing, `POST /api/agents/install-node` installs Node.js via `brew` / `winget` when available.
