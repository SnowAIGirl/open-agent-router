# Changelog

Notable changes to Open Agent Router. Versions follow the release version in `package.json`.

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
