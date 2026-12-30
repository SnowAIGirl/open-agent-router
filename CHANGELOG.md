# Changelog

Notable changes to Open Agent Router. Versions follow the release version in `package.json`.

## [1.0.2] — 2026-12-31

### Reliable Stop State, Agent Session Defaults & Remote Attachment Proxy

- **Immediate Process-Tree Stop & `stopping` State**: Call `killProcessTree(run.process.pid)` directly inside `stopRun()` as a safety net after aborting, expose `stopping: boolean` on `SessionRuntime`, and show `停止中…` in the Workbench stop button until the process exits.
- **Stop Forcing `models()[0]` on Unspecified Model**: Remove `(await this.models())[0]` fallbacks in `codex` `sendTurn()` / `spawnCodexDetached()` and `defaults()`, plus `defaults()` `[0]` fallbacks across `hermes`, `antigravity`, `dsh`, and `kimi`, so unset models truly follow each agent's own native config (e.g. `~/.codex/config.toml`).
- **Agent-Level Session Defaults**: Add optional `defaultModel`, `defaultReasoning`, `defaultPermission`, and `defaultCwd` fields to `agents.json` / `GET /api/agents` / `PATCH /api/agents/:slug`, expose `availableModels` and `nativeDefaultModel` / `nativeDefaultReasoning`, and wire dropdown selectors (not free-text inputs) in both the React Workbench and legacy Vue UI. Updating `newSessionPermission` now syncs `agents.json`'s `defaultPermission` so external API launches stay consistent.
- **Backfill Observed Session Metadata**: New sessions launched through `POST /api/sessions/:agent/messages` (sync, async, and stream) persist resolved effective parameters into `session_meta`, and backfill actual observed `meta.model` / `meta.reasoning` / `meta.cwd` from the native session record once available.
- **Remote Server Attachment Proxy**: Add `GET /api/sessions/files/proxy?url=...&download=1` (`http`/`https` only, sandboxed, `nosniff`, 30s timeout) and route loopback URL attachments through OAR when viewing from a remote host or node in both React and Vue UIs while hiding local open/reveal actions.

## [1.0.1] — 2026-12-29

### DeepSeek Harness ACP, Multimodal Attachments & Real Model/Reasoning Fidelity

- **DeepSeek Harness (`dsh`) ACP Upgrade**: Switch `dsh` sending from one-shot `headless --json` to `dsh --profile acp` (JSON-RPC over stdio) with live streaming text, thinking/tool activity updates, dynamic model & `reasoning_effort` (`off` / `low` / `high` / `max`) switching, permission bridging, and `session/cancel`.
- **Preserve Native `dsh` Reasoning Levels**: Keep `dsh`'s full native `['off', 'low', 'high', 'max']` effort list instead of intersecting it down against generic catalog entries, and map `off` to `Off` in `sessionEffortLabel()`.
- **Real Model Echo (No Fake Default Label)**: Remove the misleading "默认模型" placeholder in both the React Workbench and legacy Vue composer; resolve and highlight the actual model (`prefs.model → activeMeta.model → agent.defaultModel → modelOptions[0]`).
- **Session Duration, Tokens & Context Window**: Return aggregated `durationMs`, `lastDurationMs`, `runCount`, fallback summed `tokens`, and catalog `contextWindow` / `vision` / `reasoningEfforts` from `GET /api/sessions/:agent/:id`, displayed directly in the session header alongside per-model effort filtering.
- **Full-Pipeline Multimodal Attachments**: Unify native image/file attachment extraction across `codex`, `claude`, `hermes`, `kimi`, `openclaw`, `opencode`, `dsh`, and `antigravity`, add attachment cards/galleries in both UIs, and preserve URL/base64/`inlineData`/`inline_data` images across protocol converters.
- **Reliability Fixes**:
  - Inspect full request body (not only first 64 KB) for multimodal vision routing filter in `proxy.ts`.
  - Apply `last-writer-wins` timestamp check when `prefs.reasoning === ''` in `session-prefs.ts` so newer native CLI changes aren't masked.
  - Fix `AgentIcon` transient failure caching & letter flashing with synchronous resolved SVG caching.
  - Restrict `POST /api/sessions/files/open` to local clients without forwarded headers.

## [1.0.0] — 2026-12-28

### Next-Gen Workbench, 3-Source Model Catalog & Cross-Platform Hardening

- **Next-Gen React Workbench (`⌘K` & Bento Command Center)**:
  - Add global `⌘K` / `Ctrl+K` **Command Palette** (`CommandPalette.tsx`) for instant fuzzy navigation across sessions, projects, admin sections, and quick actions.
  - Upgrade **Admin Overview** into a 4-card Bento KPI Command Center (ready agents, live model health bar, accounts/groups, cumulative proxy traffic & tokens) with one-click copy for OpenAI/Anthropic/Gemini proxy URLs.
  - Redesign **Agent Management** into a `cc-switch`-style 2-column card grid with inline model-routing switchers (`group` / `account` / `model` / official) and clean action footers.
  - Add live session-count badges to `IconRail`, port/active-run telemetry to `StatusBar`, and 4-second silent background session list sync + instant state-transition refresh in `ContextSidebar`.
  - Complete feature parity for **Projects** (inline edit, agent bind/unbind + `/p/<project>/<agent>` proxy URL copy, task status transitions & delete), **Tasks** (2.5s auto-polling, status filters, approval comments, expandable step output & jump-to-session), and **Routing** (full System Prompt rewrite rule CRUD).
  - Introduce reusable keyboard-friendly **`SearchSelect`** across provider presets (314+), group model pickers, project assignment, agent filters, and task switchers.
- **3-Source Model Catalog & Provider Presets (`core/model-catalog`)**:
  - Aggregate **`models.dev`**, **`OpenRouter`**, and **`LiteLLM`** (`scripts/build-model-catalog.ts`) into 314+ provider presets and 18,000+ model capability records (`contextWindow`, `maxOutputTokens`, `vision`, `reasoningEfforts`, `deprecated`).
  - Auto-sync every 24h via R2 (`oar-down.snow-agent.com/model-catalog.json`) with automatic 3-source fallback and built-in offline baseline, exposed at `GET /api/catalog`, `POST /api/catalog/sync`, and `GET /api/catalog/lookup` (plus `oar_catalog_lookup` / `oar_catalog_sync` MCP tools).
  - Enrich **Accounts** with searchable provider presets and **Models** with `识图`, context-size, reasoning-effort, and deprecation badges.
- **Structured Module Logs & Full URL Query Sync**:
  - Upgrade `appendModuleLog` / `parseModuleLine` (`core/proxy/file-logger.ts`) to persist structured JSON metadata (`endpoint`, `agent`, `model`, `reasoning`, `permission`, `sessionId`, `durationMs`, `prompt`, `error`) while remaining backwards-compatible with legacy log lines, and fix `queryModuleLogs()` date-descending sorting.
  - Sync active tabs, sub-views, filters, and selected items to URL parameters across both the React Workbench and legacy Vue UI so page refreshes preserve state.
- **Cross-Platform Agent Install & Compatibility**:
  - Race `registry.npmjs.org` and `registry.npmmirror.com` for agent update checks, auto-fallback `npm install -g` to `npmmirror` on network failures, strip noisy `npm warn install-scripts` output after auto-allowed retries, support standalone non-Node installers, and add `POST /api/agents/install-node` (`brew` / `winget`).
  - Expand `ensureUserBinPath()` (`core/config/index.ts`) to scan `~/.nvm/versions/node/*/bin`, `~/.fnm`, `~/.volta`, `~/.bun`, `~/.cargo`, `pnpm`, and `/Applications/DeepSeek Harness.app` so `dsh` and multi-version CLIs are reliably detected.
  - Set `WEBKIT_DISABLE_DMABUF_RENDERER=1` on Linux (`src-tauri/src/main.rs`) to prevent WebKitGTK blank viewports on Ubuntu.

## [0.0.22] — 2026-12-27

### Antigravity Enterprise Gateway & Built-In Model Catalog

- **Antigravity Enterprise Gateway (`~/.gemini/config/config.json`)**: Switch `antigravity` configuration generation to native `gateway` + `models` (`defaultModelId` / `modelId`) with `--gemini_dir` project/role isolation, clean restore on disable, and `/v1beta/models` proxy discovery support.
- **Third-Party Reasoning Effort (`@effort-*`)**: Automatically expand reasoning-capable models in Antigravity `models.list` into `@effort-<level>` variants and strip the suffix while injecting `reasoning_effort` in the OAR proxy.
- **Official Model Catalog & Per-Model Overrides**: Bundle `assets/models.json` with vendor, lifecycle status (`active` / `deprecated` / `retired`), supported `protocols`, `contextWindow`, `maxOutputTokens`, `supportsImages`, `supportsThinking`, and `reasoningLevels`, add periodic background sync (`GET /api/model-catalog`, `POST /api/model-catalog/sync`), and expose capability metadata + SQLite overrides on `models`.

## [0.0.21] — 2026-12-27

### Session Tokens, Antigravity Live Status & Interactive Questions

- **Per-Session Token Usage**: Populate `meta.tokens` (and per-message `tokens` where available) across `codex`, `claude`, and `antigravity` adapters, and display session token totals in the React workbench header.
- **Antigravity Real-Time Status**: Detect and watch active native Antigravity turns (`antigravity-local` via `transcript.jsonl` and `.db-wal`) in `sessionRuntime` / SSE, and emit live `onActivity` updates for `agy` CLI `step_update` events.
- **Interactive Approvals & Questions (`waiting_for_input`)**:
  - Unify `waiting_for_approval` (with explicit `options`) and add `waiting_for_input` across `sessionRuntime`, `/api/runs/:runId`, `/api/sessions/:agent/:id/state`, SSE, and the `oar_answer_question` MCP tool (`POST /api/runs/:runId/questions/:requestId`).
  - Support bidirectional `AskUserQuestion` & tool permissions in Claude Code via `--input-format stream-json --permission-prompt-tool stdio`.
  - Render interactive option-selection and custom-answer cards in both the React workbench and legacy Vue UI.
- **Hermes Gateway & Permission Persistence**: Relax Hermes Gateway probe timeout from `1_500ms` to `5_000ms`, return `hermes-gateway-unavailable` when Gateway is unreachable on non-CLI sessions, and persist `permission` consistently to `session_meta` across new and resumed turns.

## [0.0.20] — 2026-12-23

### External Agent Discovery & Defaults API

- Add `GET /api/sessions/agents/:agent` (supporting aliases such as `claude-cli`, `kimi-code`, `agy`, `deepseek-harness`) to query an agent's selectable `models`, `reasoningLevels`, `permissions`, working directories (`cwds`, `defaultCwd`), and active new-session defaults (`defaultModel`, `defaultReasoning`, `defaultPermission`) in one call.
- Implement `defaults()` across `codex`, `claude`, `hermes`, `kimi`, `dsh`, and `antigravity` adapters to read each agent's configured default model and reasoning effort.
- Expose `defaultModel`, `defaultReasoning`, `reasoningLevels`, `permissions`, `cwds`, and `defaultCwd` consistently across `GET /api/sessions/agents`, `GET /api/agents`, and the `oar_list_agents` MCP tool (with optional `agent` filter).

## [0.0.19] — 2026-12-23

### Visual Workflow Designer

- Replace the read-only workflow view in the React workbench with a full interactive DAG designer: add `agent`, `script`, `http`, `condition`, and `human` nodes, drag nodes freely, pan/zoom the canvas (`40%–180%`), auto-layout with smart back-edge routing, edit node properties & template variables, toggle YAML source mode, create from templates, and manage public webhook share links.

### Session Workbench & Attachments

- Add click-to-open, inline local image previews, and a right-click context menu (`Open`, `Reveal in Folder`, `Preview`, `Download`, `Copy Path`) for agent-returned file links and attachments (`POST /api/sessions/files/open` and `GET /api/sessions/files/raw`, including percent-decoded paths).
- Show per-file diffs inline directly beneath each edited file row in session activities, add a floating jump-to-bottom button, inline queue editing, dynamic approval cards, auto-resizing composer, and require explicit reasoning-effort selection when picking a reasoning-capable model.
- Persist new-session `model`, `reasoning`, `cwd`, `permission`, and `projectId` reliably on stream completion and migrate draft preferences immediately upon session creation.

### Performance & Admin

- Eliminate double transcript reads on `?tail=50` across `codex`, `claude`, `dsh`, and `antigravity`, skip duplicate SSE initial-snapshot refreshes, and enable stale-while-revalidate (SWR) caching for Antigravity transcripts.
- Add full group settings (`retryOnFailure`, `crossModelRetry`, `maxRetries`, `modelCooldownSeconds`, rename, per-model weight/priority, and per-model recover), inline account editing, and manual model creation in System Settings.

## [0.0.18] — 2026-12-21

### Session Approvals & Permissions

- Add live run approval handling across adapters, session runtime, SSE stream (`approvals`), and `POST /api/runs/:runId/approvals/:requestId`, plus the `oar_answer_approval` MCP tool (`once` / `deny`) and `POST /api/runs/:runId/stop`.
- Add global and per-agent default permissions for new OAR-created sessions (`newSessionPermission` in Settings and Agent configuration), reflected in both the React workbench and Vue UI.

### Workbench, Adapters & Fixes

- Add a bottom `StatusBar` in the React workbench showing live OAR service status with quick navigation to maintenance settings.
- Improve Codex `turn.failed` / `error` message extraction and completion status, refine Claude / Hermes / OpenClaw adapters and transcript/control handling, and add unit tests for Claude, Codex, Hermes, OpenClaw, and async session runs.

## [0.0.17] — 2026-12-19

### Background Agent Runs

- Start or resume sessions in the background with `async: true`. Poll `/api/runs/:runId` for output and results, inspect the latest recorded run with `/api/sessions/:agent/:id/state`, or stop an active run when its adapter supports cancellation.
- Add background execution to MCP `oar_run_session` and introduce `oar_get_run`. Document both in the OAR skill.
- Reset idle timers when supported adapters report activity. Accepted background runs continue after a client disconnect, subject to adapter and upstream limits.

### Session Workbench

- Stream session and sidebar status updates to both the React workbench and the classic Vue UI. Observe local Codex and DeepSeek Harness activity from their session logs.
- Add expandable activity summaries, tool output, and per-edit Diff previews. Add queue editing and preserve status and caller filters across refreshes and browser navigation.
- Add grouping and sorting controls to the React sidebar. Improve user message bubbles and running indicators in both themes.
- Route Hermes CLI-owned history through the CLI when resuming, including sessions relabelled `local`. Filter DeepSeek Harness context checkpoints from the conversation.

## [0.0.16] — 2026-12-18

### Fix remote UI IPC (0.0.15 regression)

- The 0.0.15 shell loads the UI from `http://127.0.0.1:26969`, which Tauri treats as a remote origin. Tauri v2 denies app commands to remote pages unless an app-manifest permission exists, so `get_admin_token` was rejected and every API request failed ("登录失败。").
- Declare the shell's commands in `build.rs` (`tauri_build::AppManifest`) and grant them in the default capability (`allow-get-admin-token`, `allow-get-keep-dock`, `allow-set-keep-dock`, `allow-quit-app`, `allow-start-service`).
- The Vue API client now continues without an admin token when the Tauri invoke fails instead of aborting every request.
- Login page shows string rejections as-is; the password-length hint now says 8 characters.
- `minShellVersion` is 0.0.16 (the 0.0.15 shell is affected by this regression).
- Dev mode: `InitGate` only redirects to the service UI in production builds, so `npx tauri dev` stays on Vite (26970) instead of landing on the API port and getting `Cannot GET`.

## [0.0.15] — 2026-12-18

### Desktop shell loads the data-dir UI

- The Tauri shell now navigates its main window to `http://127.0.0.1:26969/` once the local service is healthy instead of staying on the UI embedded in the app bundle. Hot updates to `~/.open-agent-router/ui-dist` now show up in the desktop window after a reload/restart (a new shell build is still required to adopt this).
- Allow Tauri capabilities for the `http://127.0.0.1:26969/*` origin so the server-served UI keeps tray/window/IPC behaviour.
- `InitGate` redirects the embedded bootstrap page to the service UI after the health check, covering slow starts and the retry path.

### Fixes

- Remove `sessionStorage` from the auth gate and login view (restricted in some webviews). The login page now emits an `authenticated` event instead of relying on a storage flag, fixing the dead "已完成认证 / 进入应用" card.

## [0.0.14] — 2026-12-18

### Listen on 0.0.0.0 by default

- `oar start` now binds all interfaces (`OAR_HOST` still overrides) instead of `127.0.0.1`; the `--server` flag is gone. Reachability is governed by the IP allowlist and login, not a mode switch.
- Help text and module comments updated to match.

### Fixes

- Login flow: when the outer auth gate failed its first status check (e.g. during a service restart) and the login page later found the peer was already trusted, it stopped on a dead "已完成认证" card. It now retries once automatically and offers an "进入应用" button.

## [0.0.13] — 2026-12-18

### Access Control Rework

- Replace the local/server mode switch with per-request trust: source ranges in the allowlist (`127.0.0.0/24`, `100.64.0.0/10`, `198.18.0.0/15`) need no credentials; every other source is denied and recorded by socket IP, then approved or blocked from the new **访问控制** page (Vue and React).
- Remove `deploymentMode`, `/auth/mode`, `isEnvServerMode`, and the local-mode admin branch; `OAR_HOST` alone decides the listen address.
- Remove the Proxy Keys subsystem entirely (`/proxy-keys`, `oar-sk-*`, the admin UI card). The `/v1/*` and `/agent/*` surfaces now accept the allowlist, a login cookie, or the admin token.
- Remove the remote OAR work-mode (remote config / remote-full forwarding, the remotes API and UI). `0.0.0.0` plus the allowlist covers remote access; the forwarding layer is gone.

### Passwords and Sign-in

- First run must set an admin password before the app renders — even from an allowlisted address — and `/auth/setup` is refused unless the caller is allowlisted (prevents an external peer claiming the instance).
- Reject weak passwords on setup, password change and `oar passwd` (< 8 chars, common words, repeated characters, all digits). No mandatory character classes.
- Rate-limit failed logins: 5 attempts per socket IP then a 5-minute cooldown (429 with `retryAfterSeconds`).
- Read the password hash from the database on every check, so `oar passwd` or a manual delete takes effect without restarting.
- Add a browser login/setup page (Vue `LoginView` and the existing React `LoginGate`), plus the "forgot password → `oar passwd`" hint.
- Document access control and the new password rules in `skills/oar.md`.

### Fixes

- Fix the React workbench blank screen caused by the TopBar work-mode badge referencing a removed value.
- Drop unused work-mode state, proxy key state and obsolete `/auth/status` fields from the React client.

## [0.0.12] — 2026-12-14

### React Workbench & Native Projects

- Introduce the new React Workbench (`/workbench`) with unified multi-agent session browsing, cascading model/reasoning selection, readable typography, and integrated management views.
- Add automatic native project discovery across Claude Code, Codex, Antigravity (CLI & Desktop), Hermes, OpenCode, Kimi Code, DeepSeek Harness, and Claude Desktop (including Windows `%APPDATA%\Claude` and case-insensitive path matching).
- Add an independent Logs view, a slide-over Console & Live Capture drawer, standalone capture window support, and one-click OAR update check / hot-update progress in System Settings.

### Alias-Free Routing & OAR MCP

- Remove manual model alias tables; OAR now performs automatic model mapping and exposes group models directly on `/v1/models` with seamless Claude Desktop compatibility.
- Add built-in `oar mcp` server (stdio & HTTP) so agents can discover and collaborate with other OAR-managed agents.

### Work Modes, Auth & Cross-Platform Fixes

- Add three global work modes (`local`, `remote_config`, `remote_full`) with `X-OAR-Hop` loop prevention, plus web UI switching for Server Mode with admin password and Proxy Key authentication.
- Fix Windows one-click CLI installs (PowerShell execution for Hermes, UTF-8 output decoding, install concurrency lock, and process-tree timeout cleanup) and fix production token injection in the React workbench build.

## [0.0.11] — 2026-12-11

### Windows Compatibility

- Resolve Hermes' data directory per platform: `%LOCALAPPDATA%\hermes` on native Windows, `~/.hermes` elsewhere (with `HERMES_HOME` still winning). Every Hermes consumer now shares the resolver — `state.db`, `config.yaml`, `.env`, `profiles/`, history import, config generation/restore, profile auto-detect, skills lookup, and the voice runtime — so a healthy Windows install no longer looks like "Hermes is not installed".
- Resolve and launch agent CLIs through one cross-platform helper: bare names are looked up on `PATH` (including Windows `PATHEXT`), npm `.cmd`/`.bat` shims run through cmd.exe with correct argument quoting, console windows stay hidden, and aborts/timeouts kill the whole process tree (`taskkill /T /F` on Windows) instead of a POSIX process group id that does not exist there.
- Find the Hermes executable under its resolved home (venv `Scripts\hermes.exe`, `bin/`, or `PATH`) and use Windows venv Python (`Scripts\python.exe`) for the voice runtime.

### Agent Discovery

- The agent list now returns install guidance for a missing CLI — the expected binary, a platform-correct install command, and an official docs link. The Agents page renders an inline reminder (copy command, open docs, re-check) instead of only a "not installed" pill.
- Each agent now carries an explicit callability state: `Callable` (OAR can start it and send turns), `No CLI` (installed is required first), or `Config only` (OAR can only write its routing config — e.g. Claude Desktop, GitHub Copilot CLI). The Agents page shows this as a coloured pill with a tooltip explaining why.
- The Hermes agent detail page reports the Hermes API server state (disabled / enabled but not answering / running) and can enable it in one click: writes `API_SERVER_ENABLED` and `API_SERVER_KEY` into Hermes' `.env`, restarts the gateway once, waits for the endpoint, and shows the gateway output on failure.
- WeChat's Hermes-unavailable message now distinguishes a disabled API server from an unreachable one and points at the one-click enable.

### WeChat and Sessions

- Antigravity joins the WeChat agent list; add an OpenCode reader backed by OpenCode's own sqlite store (`session` / `message` / `part`), so its sessions list, read and send.
- An installed CLI can now be listed and messaged without a bound model — every adapter leaves the model flag optional, so the CLI falls back to its own configured default.
- Pinned sessions sort first in `/sessions` and are marked with a pin, matching the OAR session list.
- Unusable agents state the reason instead of vanishing from `/agent` (missing model, CLI not installed, OpenClaw gateway config, or the specific Hermes failure).

### Ports, Probes and Updates

- Port lookups fall back `ss` → `fuser` → `lsof`, so `oar start`/`stop`/`status` work on minimal Linux installs where `lsof` is absent.
- A CLI counts as installed only when `--version` prints a version — a shell's "not found" message used to be read as success, listing CLIs that could not run.
- An unknown desktop-shell version no longer means "needs reinstall"; the shell persists its version to `shell-version` so a core started by systemd/launchd can read it.
- `compareSemver` ignores prerelease suffixes instead of parsing them as `NaN`.

## [0.0.10] — 2026-12-10

### Agent Availability & Hermes Discovery

- Treat Hermes as usable from WeChat and the agent list whenever its API answers; the `custom:<name>` provider convention no longer decides whether it can be listed or messaged. OAR only proxies — which upstream Hermes talks to stays Hermes' business.
- Show why an agent is unavailable in `/agent` instead of silently omitting it: missing model binding, CLI not installed, unsatisfied OpenClaw gateway config, or an unreachable Hermes API (with the specific Hermes reason).
- Derive the Hermes home directory from the resolved binary (walking up to the ancestor that holds `state.db`) rather than guessing a platform path, and resolve `venv/Scripts/hermes.exe` on Windows.
- Resolve Hermes through its venv in the agent probe, and stop waiting for CLI exit when a version string has already been printed — `hermes --version` stays alive to run an update check.
- Reuse in-flight probes so concurrent requests spawn each CLI once, and warm the probe cache on startup.

### Workflows and Jobs

- Add the workflow/jobs module: job runner with condition retry and human approval gates, detached codex log reconciliation across restarts, a process registry, and `WorkflowsView` / `JobsView` / `WorkflowCanvas` in the UI.

## [0.0.9] — 2026-12-05

### Desktop Shell Version Gate & In-App Installer

- Add `minShellVersion` support in `package.json`, `release/manifest.json`, and R2 `latest.json`, alongside `OAR_SHELL_VERSION` injected by the Tauri desktop shell (`src-tauri`).
- Distinguish Core version and Desktop Shell version in Settings and the update dialog, showing a clear reinstall prompt whenever `shellVersion < minShellVersion` (including legacy shells after a core hot-update).
- Add `POST /api/update/install-shell` and in-app installer download with live progress bar; on macOS automatically mount the `.dmg`, replace `/Applications/Open Agent Router.app`, run `xattr -cr` and ad-hoc `codesign`, and relaunch (with Windows passive `.msi` install and Linux `.deb` folder reveal).
- Fix `release.yml` YAML indentation when propagating `minShellVersion` into `latest.json`.

## [0.0.8] — 2026-12-05

### Release Binary Fixes & Website Docs

- Normalize SQLite `readOnly` / `readonly` options in `core/db/driver.ts` for Bun runtime compatibility, fixing missing Hermes, OpenClaw, and Antigravity session lists in compiled release binaries.
- Strip bundle-scoped `OAR_RESOURCES_DIR`, `OAR_ASSETS_DIR`, and `OAR_UI_DIST_DIR` when `initFromApp()` spawns `oar start` so in-app `ui-dist` and `assets` hot-updates are not shadowed by older `.app`/`.exe` bundles.
- Fix `release.yml` R2 uploads by searching artifacts recursively, converting spaces to dots in installer filenames, and updating `latest.json` only when all builds and uploads succeed.
- Add multilingual (`zh-CN`, `en`, `ko`) WeChat Bridge documentation (`wechat.mdx`) and list Antigravity (`agy`) and DeepSeek Harness (`dsh`) in `agents.mdx` on the website.

## [0.0.7] — 2026-12-05

### Multi-Agent Sessions & WeChat Remote Bridge

- Add unified multi-agent session management (`list`, `read`, `rename`, `delete`, `send`) across Claude Code, Codex, Antigravity (CLI & Desktop), Hermes, Kimi Code, DeepSeek Harness (`dsh`), and OpenClaw, with warm CLI session support.
- Add WeChat Remote Bridge (`core/wechat/`): QR pairing, direct commands (`/agent`, `@agent`, `/sessions`, `/resume`, `/new`, `/model` two-step & one-shot, `/reasoning`, `/title`/`/rename`, `/oar status`, `/usage`, `/oar language`, `/help`, `停`/`stop`), anchored natural-language shortcuts, numeric quick-pick, last-writer-wins model/reasoning sync, native command passthrough, Markdown-formatted replies, and encrypted bidirectional image/document/archive attachments.
- Add agent disable/enable configuration support (`core/config-manager/disable.ts`) and update session workspace UI, i18n (`zh-CN`, `en`, `ko`), `README.md`, and `skills/oar.md`.

## [0.0.6] — 2026-12-01

- Increase proxy request body size limit to `256mb`.
- Strip leading `v` from `latestVersion` in R2 `latest.json` and align release packaging versions.

## [0.0.5] — 2026-11-06

This release consolidates changes since the local 0.0.4 version commit (`0c729f4`), including committed changes and the current working tree. Intermediate 0.0.6/0.0.7 labels in development commit messages do not represent separate releases here.

### Routing, Accounts, and Protocol Compatibility

- Add agent/project binding overrides by group, account, or model, plus a `sequential_retry` strategy that moves to the next healthy model after a failed attempt.
- Select models from a combined name/alias match pool using the configured group strategy, instead of always preferring aliases over model names.
- Add filterable model selection with account names, and expose OpenAI Chat Completions, Anthropic, Responses, and Gemini protocol choices for custom accounts as well as vendor accounts. Preserve legacy protocol selections when editing.
- Detect upstream billing/quota errors such as `insufficient_quota`, overdue balances, and insufficient balances. Apply a 30-minute account-level cooldown and show the affected account in error messages and an overdue badge in the model list.
- Improve account/model cooldown expiry and manual recovery. Client disconnects no longer penalize healthy upstream models; non-inference endpoint probes no longer incorrectly cool down a model.
- Learn upstream maximum-token requirements from compatible 400 errors, persist the limits, retry the same model once with corrected parameters, and clamp/inject those parameters on subsequent requests. Decode escaped JSON error messages before matching limits.
- Fix agent/profile path resolution so protocol prefixes such as `v1` and `v1beta` are not mistaken for profile names.
- Fix native Responses streaming usage extraction from `response.usage`, including input/output tokens and `input_tokens_details.cached_tokens`. Existing log entries are not automatically backfilled.
- Complete Chat Completions → Responses streaming events with accumulated text, content parts, reasoning summaries, tool-call outputs, and final `response.output`; avoid adding a second `resp_` prefix to upstream IDs.

### Agent Profiles and Configuration

- Add independent Hermes/OpenClaw profiles with per-profile bindings, configuration generation, checks, and `/agent/:name/:profile/*` routing.
- Detect existing local profiles at startup and merge missing profiles into the agent configuration. Add a profile-oriented agent detail page and profile isolation controls.
- Extend agent configuration templates and binding handling across supported clients; add a context-size fallback for Kimi Code configurations.
- Add configurable request-time prompt rewriting with exact, prefix, and contains rules, managed from Settings without restarting. Unconfigured or disabled rules leave requests unchanged; backend rules also support explicit field paths and wildcard targets.
- Stop generating OAR-managed role, memory, and task Markdown blocks in agent instruction files. Configuration regeneration removes existing OAR-marked blocks while preserving text outside those markers; this does not by itself disable request-time injection.

### Administration and Access Control

- Add a persistent local admin token for protected management API requests, accepted through `X-OAR-Token` or Bearer authorization. Integrate token handling into browser UI, CLI, and Tauri access.
- Restrict browser CORS origins to the configured local development/app origins. Health and the log/event SSE endpoints remain token-exempt; proxy routing is separate from management API authentication.
- Add an event stream used by collaboration and background modules.

### Desktop, Logs, and Interface

- Add desktop route/capture tabs and inline capture viewing, while retaining standalone capture routes.
- Expand log views with persisted module logs, module/level filtering, and time-range selection improvements. Distillation/import diagnostics can be inspected separately from proxy request logs.
- Improve project card layouts, profile/binding controls, group-panel scrolling, agent-page layout, shared page spacing, terminal layout, and theme styling.
- Update English, Simplified Chinese, and Korean translations for the added controls, status messages, and errors.

### Installation and Updates

- For same-version desktop bundles, compare component hashes in the bundled/local manifests and synchronize changed binary, UI, or asset components. Do not downgrade a newer installation when opening an older bundle.
- Restart the service when the binary or cached assets change; avoid restarting an already running service for UI-only changes. Persist the synchronized manifest for subsequent startup comparisons.
- Copy the update manifest after an in-app update so later app initialization uses the updated component hashes.
- Align core/UI package versions, npm lockfile root-package versions, Tauri app version, and desktop Rust package/lock entry to `0.0.5`.

### Retained Memory and Collaboration Capabilities

These capabilities were added after 0.0.4, but their main UI entry points are hidden in the current release candidate. They remain in the backend/CLI and must not be described as removed or universally disabled.

- Add roles, workspaces, task planning/dispatch, and an agent message bus for ask/notify/handoff/delegate/reply flows, inboxes, and threads. Retain task dependencies, role task views, dispatch controls, and one-click Kanban start internally.
- Add local conversation recording, retention cleanup, and incremental import of supported local session histories. Conversation history is enabled by default with a 14-day retention default, independently of whether hive-mind distillation is enabled.
- Add structured first-pass and cross-agent memory distillation, model-group selection, quality checks, batch processing support, and thinking controls.
- Add memory types, priorities, ACL visibility evaluation and previews, agent-level sharing/injection opt-outs, per-request `x-oar-hivemind: off`, retention, feedback, and retrieval tracking.
- Improve memory summaries with content limits, sentence-aware previews, priority/freshness selection, and removal of automatic trust-score increases caused solely by repeated injection.
- Retain `oar memory`, `oar blackboard`, agent sharing/injection switches, and `oar chat` commands, plus Hermes/OpenClaw runner support.

### Feature Availability and Upgrade Notes

- Hide Role, Memory, and Workspace sidebar entries, the project Kanban entry, and Memory/Collaboration settings sections. Direct page routes, management APIs, and CLI functions remain present.
- Hive-mind distillation, automatic memory configuration regeneration, and the collaboration dispatcher default to off. Request-time hive-mind injection requires both `hivemindEnabled` and `injectHivemind` to be explicitly enabled.
- Existing enabled settings are not forcibly reset during upgrade. Schedulers/listeners still start, and applicable enabled settings can activate backend behavior even though its settings UI is hidden.
- Markdown block generation is disabled separately from those switches; request-time injection and conversation recording have different controls.
- Existing integrations calling protected `/api/*` endpoints must supply the admin token. This change does not mean every endpoint or proxy request is token-protected.
- Database changes add role/memory/task/history structures and binding fields; fix memory-priority index creation for existing databases by creating it after the relevant column migration.

### Website and Documentation

- Fix client-side version retrieval on download pages and refresh homepage/download copy and vendor/model data.
- Add the MIT license, fix README documentation links, and extend CLI/skill/concept documentation in English, Simplified Chinese, and Korean. Some retained memory/collaboration documentation describes backend capabilities whose UI entry points are currently hidden.

## [0.0.4] — earlier
- Initial public release: per-project routing, group auto-routing + rate-limit retry, mixed-provider auto-switching, model alias, keypool + protocol auto-adapt, dashboard & analytics, i18n UI.
