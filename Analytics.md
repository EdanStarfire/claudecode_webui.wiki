# Analytics

Analytics tracks per-turn token usage and estimated cost for every session, and surfaces it as a dashboard so you can see where the fleet's Claude spend is going. It is a real, working feature (backed by its own SQLite database), not a stub.

## What's tracked

Every completed agent turn is recorded by `AnalyticsStore.record_turn()` (`src/analytics_store.py`) into a `turn_usage` table, keyed by `session_id` + `turn_seq`, with:

- `model` - the model used for that turn
- `input_tokens`, `output_tokens`
- `cache_write_tokens` (normalized from the SDK's `cache_creation_input_tokens`), `cache_read_tokens` (from `cache_read_input_tokens`)
- `sdk_total_cost_usd` - the cost the SDK itself reported for the turn, if any
- `ts` - write timestamp

Writes are idempotent (`INSERT OR IGNORE`), so replaying the same turn on restart doesn't double-count. A `session_usage` table is kept as a running aggregate per session, re-summed from `turn_usage` on every write so it stays consistent. Both tables live in `data/analytics.db`, managed by `AnalyticsDB` (`src/analytics/database.py`), a separate SQLite file from the audit database's `audit_events` table (see [[Audit Log]]) - same file, different tables, same connection manager.

## Cost estimation

Raw token counts are turned into an **estimated** dollar figure using a configurable per-model pricing table, `PricingConfig` (`src/config_manager.py`, see [[Settings Reference]]): USD-per-million-token rates (`input`, `output`, `cache_write`, `cache_read`) per model, with a `default_model` fallback. This is applied client-side of the SQL query, in `src/analytics/aggregator.py` - the estimate is independent of (and shown alongside) the SDK's own `sdk_total_cost_usd`/`sdk_reported_cost_usd` figure. If a model has no configured rates, `rates_known` is `false` and cost is reported as unknown rather than silently zero.

## API

A single endpoint drives the dashboard: `GET /api/analytics/usage` (`src/routers/analytics.py`), with:

- `since` / `until` - Unix-second range (defaults to the last 24h)
- `session_ids`, `models` - optional comma-separated filters
- `group_by` - `session`, `hour`, or `day`

`group_by=session` returns one row per session with summed counts, estimated cost, and totals (enriched with `session_name`, `is_minion`, `parent_session_id` from `SessionManager`). `group_by=hour|day` returns time-bucketed rows broken down both `by_token_type` and `by_model`, plus fleet-wide totals. If the analytics DB failed to initialize, the endpoint returns `503` rather than pretending there's no data.

## UI

Reachable at `/analytics` (`AnalyticsView.vue`, router `name: 'analytics'`), which composes:

| Component | Role |
|---|---|
| `AnalyticsFilters.vue` | Time-range presets (`1h`, `6h`, `24h`, `7d`, `30d`) or a custom range, plus model filter and session-name search |
| `AnalyticsSummaryCards.vue` | Four stat cards: Total Cost, Total Tokens (with input/output chips), Sessions, Top Spender |
| `AnalyticsTimeSeriesChart.vue` | Stacked chart over the bucketed data, toggleable between grouping by token type or by model, and between cost/token metrics |
| `AnalyticsSessionTable.vue` | Per-session breakdown table |
| `AnalyticsEmptyState.vue` | Shown when there's no usage data in range |

State and fetch logic live in the `analytics` Pinia store (`frontend/src/stores/analytics.js`), which fires both a `group_by=session` and a `group_by=<bucket>` request in parallel on load/refresh.

## What this isn't

There's no budget/quota enforcement, no alerting on spend thresholds, and no per-project or org-level rollup beyond what you can get by filtering sessions - it's a usage/cost dashboard, not a billing or governance system.

## See also

- [[Audit Log]] - the companion event-level history, stored in the same `analytics.db` file
- [[Sessions]] - session lifecycle and the `session_id`s analytics rows are keyed on
- [[Settings Reference]] - where model pricing rates are configured
