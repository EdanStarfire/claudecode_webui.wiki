# Settings Reference

This page covers **app-level** settings - configuration that applies to the whole WebUI instance, not to any one session. It does not cover per-session/template/profile configuration (model, permissions, tools, isolation, MCP servers, watchdog thresholds, etc.) - that's `SessionConfig`, documented on [[Sessions]], [[Templates]], and [[Profiles]].

In practice, most of what you'd configure day-to-day *is* per-session config, applied through a session, template, or profile. The genuinely global settings are a much shorter list: they live in one JSON file, are loaded once into an `AppConfig` dataclass (`src/config_manager.py`), and only a subset of them have a control in the Settings UI at all - the rest are edit-the-file-directly settings.

## Where global settings live

- **File:** `~/.config/cc_webui/config.json`, created automatically on first run with safe defaults (`ensure_config_file()` in `src/config_manager.py`). Editing it and restarting the server (or, for some fields, just saving via the UI) is the only way to change these settings - there's no `--set` CLI flag.
- **API:** `GET /api/config` returns the full config (plus read-only `pricing_defaults`); `PUT /api/config` merges a partial body and persists it (`src/routers/config.py`). Only the fields listed below as UI-exposed actually have a PUT handler for external writes today - the endpoint is intentionally selective about which nested fields it accepts.
- **Settings UI:** the fields that do have a control live under **Settings → Application → Features** and **Settings → Application → Token Pricing**. Everything else in `AppConfig` is config-file-only.

For the network-binding gate specifically (`networking.allow_network_binding` / `acknowledged_risk`), see [[Network Access & Security]] - it's part of `AppConfig` but is covered in full there rather than duplicated here.

## Features (`features`)

Exposed at **Settings → Application → Features** unless noted otherwise. Fields marked "config file only" have no UI control - edit `config.json` and restart.

| Setting | Purpose | Default | UI |
|---|---|---|---|
| `skill_sync_enabled` | Whether WebUI syncs its bundled workflow skills into `~/.claude/skills/` at startup (and on-demand via "Sync Now"). Toggling it off also runs `skill_manager.cleanup_symlinks()`. | `true` | Settings → Application → Features |
| `max_peek_cards` | Cap on collapsed agent-strip "peek" cards shown before collapsing into a sentinel summary chip. | `100` | Settings → Application → Features |
| `max_subagents_per_session` | Global ceiling on concurrent subagent (`Task` tool) spawns per session; must be 1–200. | `200` | Settings → Application → Features |
| `forward_subagent_text` | Forwards subagent assistant text/thinking into the parent session's message stream (hidden from the main timeline). Takes effect on next session start. | `true` | Settings → Application → Features |
| `allow_background_agent` | Permits `Agent(run_in_background=True)` in Legion sessions instead of denying it and redirecting to `mcp__legion__spawn_minion`. Takes effect on next session start. | `false` | Settings → Application → Features |
| `resume_batch_size` | Default number of stopped sessions started concurrently by a project's "Resume Sessions" action; overridable per-operation. | `10` | Settings → Application → Features |
| `resume_batch_delay_seconds` | Default pause (seconds) between resume batches; `0` = no delay. Overridable per-operation. Added for issue #1791. | `5` | Settings → Application → Features |
| `enable_experimental_nav_header` | Opt-in compact breadcrumb nav header (project › session) replacing the project pill bar and agent strip. Applies immediately. | `false` | Settings → Application → Features |
| `disable_openai_responses_count_tokens_api` | Patches LiteLLM's `OpenAITokenCounter` to skip the OpenAI Responses token-counting endpoint (which 400s on Anthropic-shaped payloads) and fall back to local `tiktoken` counting. Issue #1473. | `true` | Config file only (rebuild the LiteLLM proxy to pick up a change) |
| `streaming_text_enabled` | Global kill switch for SDK partial-message streaming. A session only streams if **both** this and its own per-session `enable_streaming_text` are on. Issue #1486. | `true` | Config file only |

**Not the same as `skill_creating_enabled`:** `features.skill_sync_enabled` above (global, controls whether workflow skills sync to disk) is easy to confuse with `skill_creating_enabled` on `SessionConfig` (per-session/template, controls whether a session's system prompt includes guidance for creating *local* skills via the `Skill` tool). They're unrelated settings that happen to share the word "skill" - the latter is documented with the rest of session config on [[Sessions]] and [[Templates]].

## Proxy (`proxy`)

| Setting | Purpose | Default | UI |
|---|---|---|---|
| `proxy_image` | Fallback Docker image tag for the proxy sidecar on sessions that don't override it themselves (`docker_proxy_image` in session config). Issue #1050. | `claude-proxy:local` | Config file only - the Settings search index references a "Default Proxy Image" field, but no control currently renders it; edit `config.json` (`proxy.proxy_image`) or `PUT /api/config`. |

See [[Docker Isolation & Sandboxing]] for what the proxy sidecar does.

## Legion (`legion`)

| Setting | Purpose | Default | UI |
|---|---|---|---|
| `max_concurrent_minions` | Global default ceiling on concurrent minions per Legion project. Issue #1064. | `20` | Settings → Application → Features (under the "Legion" heading) |

## Background SDK calls (`background_calls`)

Suppression flags for ambient/incidental Claude Code SDK network traffic - tuned for a self-hosted/fleet posture (minimize unexpected outbound calls). All default **on** (suppressing the call) except `dont_inherit_env`, which defaults off because enabling it breaks Docker/proxy flows. Each flag maps to a specific SDK environment variable that gets set for the spawned Claude Code process when the flag is `true` (`_BACKGROUND_CALL_ENV_MAP` in `src/claude_sdk.py`) - these are outbound, process-launch env vars, not something you set yourself; they're listed here for reference only.

| Setting | SDK env var it sets | Default |
|---|---|---|
| `disable_auto_memory` | `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | `true` |
| `disable_claudeai_mcp_servers` | `ENABLE_CLAUDEAI_MCP_SERVERS=false` | `true` |
| `disable_background_tasks` | `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` | `true` |
| `disable_nonessential_traffic` | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` | `true` |
| `disable_cron` | `CLAUDE_CODE_DISABLE_CRON=1` | `true` |
| `disable_feedback_survey` | `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY=1` | `true` |
| `disable_telemetry` | `CLAUDE_CODE_ENABLE_TELEMETRY=0` | `true` |
| `subprocess_env_scrub` | `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1` | `false` |
| `skip_version_check` | `CLAUDE_AGENT_SDK_SKIP_VERSION_CHECK=1` | `true` |
| `dont_inherit_env` | `CLAUDE_CODE_DONT_INHERIT_ENV=1` | `false` (left off deliberately - breaks Docker/proxy flows) |

None of these have a Settings UI control; per-session config can opt back into some of the suppressed behavior via `auto_memory_mode`, `enable_claudeai_mcp_servers`, or `extra_env` on `SessionConfig`.

## Watchdog defaults (`watchdog`)

Global defaults for the session watchdog service (idle detection, error-rate detection). All default **off** - a template opts in by setting its own `watchdog` block, which is merged over these global defaults (`src/session_watchdog.py`: template block first, then `AppConfig.watchdog`). Per-template watchdog thresholds and actions are documented on [[Templates]]; this section is only the global fallback layer.

| Setting | Purpose | Default | UI |
|---|---|---|---|
| `enabled` | Master switch for the watchdog service. If off, both sub-watchdogs below are disabled regardless of their own `enabled` flags. | `false` | Config file only |
| `poll_interval_seconds` | How often the watchdog service polls session activity. | `60` | Config file only |
| `idle.enabled` | Enable idle/stall detection. | `false` | Config file only |
| `idle.timeout_seconds` | Seconds of inactivity before an idle alert fires. | `300` | Config file only |
| `error_rate.enabled` | Enable error-rate detection. | `false` | Config file only |
| `error_rate.min_calls` | Minimum tool calls observed before error-rate is evaluated. | `10` | Config file only |
| `error_rate.threshold` | Fraction of denied/failed tool outcomes that triggers an alert. | `0.6` | Config file only |

## Secrets backend (`secrets`)

| Setting | Purpose | Default | UI |
|---|---|---|---|
| `backend_override` | Intended to force a specific keyring backend (e.g. `"CryptFileKeyring"`). Present in the config schema but not currently read by `configure_keyring()` or anywhere else at runtime - reserved for future use. | `null` | None |
| `keyring_service_name` | Intended to override the keyring service name used for secret lookups. Also not currently consumed at runtime - `configure_keyring()` uses the hardcoded `"cc_webui"` service name regardless of this field. | `"cc_webui"` | None |

This is a different thing from the **active backend status** shown at Settings → Library → Secrets (which backend actually got selected - native OS keyring vs. the `CryptFileKeyring` fallback - plus any warning). That status comes from `GET /api/system/secrets-backend-status` / `src/secrets_keyring.py`'s in-memory state, not from these two config fields. See [[Secrets Vault]] for the keyring backend and `CC_WEBUI_KEYRING_PASSWORD` - not re-explained here.

## Pricing (`pricing`)

Exposed at **Settings → Application → Token Pricing**.

| Setting | Purpose | Default |
|---|---|---|
| `default_model` | Fallback model ID used for cost estimation when a session's actual model has no rate entry. | `claude-sonnet-4-6` |
| `rates` | Per-model USD-per-1M-token rates (`input`, `output`, `cache_write`, `cache_read`), keyed by canonical model ID. Editable per-model in the UI; edits persist to `config.json` and take effect immediately (cost is recomputed at query time, no restart needed). | Built-in table for `claude-sonnet-4-6`, `claude-opus-4-7`, `claude-haiku-4-5` (see `_default_rates()` in `src/config_manager.py`) |

`GET /api/config` also returns a read-only `pricing_defaults` block (the built-in rates) so the UI can offer a "reset to default" per model. See [[Analytics]] for how these rates get applied to actual usage.

## History retention (`history_retention`)

Rotation policy for `schedule_history.jsonl` (the append-only Legion/schedule history log), applied via `HistoryRotator` (`src/legion_system.py`).

| Setting | Purpose | Default | UI |
|---|---|---|---|
| `enabled` | Whether rotation runs at all. If `false`, the log grows unbounded (metrics are still maintained regardless). | `true` | Config file only |
| `max_entries` | Maximum entries retained after rotation. | `500` | Config file only |
| `max_age_days` | Maximum age (days) of a retained entry. | `30` | Config file only |
| `rotation_interval_seconds` | Minimum time between rotation passes. | `300` | Config file only |
| `rotation_trigger_count` | Number of new entries that forces an out-of-cycle rotation pass. | `100` | Config file only |

## See also

- [[Environment Variables Reference]] - the (much shorter) list of environment variables the server itself reads.
- [[Network Access & Security]] - the `networking` section of `AppConfig` (network-binding gate and auth token).
- [[Secrets Vault]] - the keyring backend and `CC_WEBUI_KEYRING_PASSWORD`.
- [[Docker Isolation & Sandboxing]] - what the `proxy` and `background_calls` settings interact with.
- [[Sessions]], [[Templates]], [[Profiles]] - per-session configuration, which is most of what you'll actually tune.
- [[Providers]] - provider catalog and the embedded LiteLLM proxy (`litellm_port` and related settings, which are per-instance rather than in `AppConfig`).
