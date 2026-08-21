# Audit Log

The audit log is a running, queryable history of what happened during a session: tool calls, permission decisions, lifecycle transitions, minion-to-minion comms, and watchdog alerts. It's a genuine, structured event feed — not just the chat transcript re-rendered — and it has its own screen (`/audit`) with two viewing modes.

## What's logged

`AuditWriter` (`src/analytics/audit_writer.py`) subscribes to four sources and batches everything into a single `audit_events` table (`src/analytics/database.py`), flushing every 200ms or every 50 rows:

| Source | `event_type` | Examples of `status` |
|---|---|---|
| `SessionManager` state-change callbacks | `lifecycle` | session state name (e.g. `active`, `terminated`, `error`) |
| `DataStorageManager.on_append` (message stream) | `tool_call` | `started`, `ok`, `error`, `interrupted` |
| `DataStorageManager.on_append` (message stream) | `permission` | `requested`, `allowed`, `denied` |
| `CommRouter` (Legion comms) | `comm` | `sent` |
| `SessionWatchdogService.on_alert` | `watchdog` | `alert` |

Each row (`audit_events` table) carries: `timestamp`, `source_ts`, `session_id`, `project_id`, `legion_id`, `turn_id`, `event_type`, `tool_name`, `status`, a truncated human-readable `summary` (≤256 chars — e.g. `"Edit: src/foo.py"` or `"Permission requested: Bash"`), `message_id`, and a compact `extra_json` blob with derived fields (tool name, decision, comm participants, etc.). Tool-call summaries are built from a small allow-list of fields per tool (file path for Edit/Write/Read, first 80 chars of a Bash command, grep/glob pattern) — raw tool arguments aren't copied wholesale into the summary.

A `TurnTracker` groups events into turns by watching for `user`/`result` message boundaries, so events can be grouped by `turn_id` in the UI.

## Storage

Everything is written to the same `data/analytics.db` SQLite file used by [[Analytics]] (via the shared `AnalyticsDB` connection manager, WAL mode), just a different table (`audit_events` vs. `turn_usage`/`session_usage`). There is **no retention/pruning logic** in the codebase — audit rows accumulate indefinitely; nothing in `src/analytics/` deletes old rows automatically.

## API

`src/routers/audit.py` exposes three endpoints, all backed by `AuditQueryService` (`src/analytics/audit_query.py`):

- `GET /api/audit/events` — a flat, paginated event list. Filters: `since`, `until`, `session_ids`, `project_id`, `event_types`, `turn_id`, plus `cursor`/`limit`/`offset` for pagination.
- `GET /api/audit/turns` — a turn-grouped feed: events with a `turn_id` are rolled into turns (`started_at`, grouped events); events without one (lifecycle, comm, watchdog) come back separately as `standalones`.
- `GET /api/poll/audit` — long-poll endpoint (up to 30s) used to live-tail new events; it snapshots the writer's flush cursor before querying so events written during the gap aren't missed.

All three return `503` if the analytics DB isn't initialized.

## UI

At `/audit` (`AuditView.vue`, router `name: 'audit'`), with a shared `AuditFilterBar.vue` (time range, session, project, and event-type filters — `tool_call`/`permission`/`lifecycle`/`comm`/`watchdog`, color-coded via `frontend/src/utils/auditColors.js`) and two tabs:

- **Turns** (`AuditTurnsTab.vue`, rendering `TurnCard.vue`) — the default view, grouping tool calls/permissions by conversational turn.
- **Stream** (`AuditStreamTab.vue`, rendering `EventRow.vue`/`CommRow.vue`/`LifecycleRow.vue`) — a flat, newest-first live tail. Toggling live streaming drives the `audit` Pinia store (`frontend/src/stores/audit.js`) to repeatedly call `/api/poll/audit`, prepending new events as they arrive (capped at 500 in memory).

## See also

- [[Analytics]] — the companion usage/cost feed, stored in the same `analytics.db` file
- [[Sessions]] — session states that show up as `lifecycle` events
- [[Minion Hierarchies & Communication]] — the comms that show up as `comm` events
