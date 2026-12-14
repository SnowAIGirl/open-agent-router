# Changelog

Notable changes to Open Agent Router. Versions follow the release version in `package.json`.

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
