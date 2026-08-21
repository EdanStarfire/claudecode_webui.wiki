# API Reference

Claude WebUI is a FastAPI application — every feature in the UI is backed by a REST endpoint, and the whole surface is self-documented via FastAPI's built-in interactive docs. This page is an orientation to that surface, not a substitute for it.

## Base URL and auth

- The API is served from the same process and port as the UI itself — by default `http://localhost:8000`, or wherever you pointed `--host`/`--port` (see [[Installation]]).
- Every route is prefixed `/api/...` except a small set of top-level utility routes (`/`, `/health`, `/docs`).
- When authentication is enabled (any non-localhost bind, or `--force-auth`), requests must carry the operator token either as an `Authorization: Bearer <token>` header or a `?token=<token>` query parameter — checked by `AuthMiddleware` in `src/web_server.py`. A handful of paths are exempt (root HTML, `/health`, `/api/auth/check`, static assets, and a couple of endpoints that carry their own per-session bearer token, e.g. session secret-resolve and proxy write-back routes). See [[Network Access & Security]] for the full token model.
- WebSocket connections (`/ws/ui`) authenticate separately at connect time rather than through the HTTP middleware.

## Interactive docs

FastAPI auto-generates Swagger UI at **`/docs`** and ReDoc at **`/redoc`** from the live route definitions — every endpoint, request/response schema, and field description is there and always in sync with the running code. That's the authoritative, endpoint-level reference; this page intentionally doesn't duplicate it.

## Router groups

The API is split into per-domain routers under `src/routers/`, all mounted onto the same FastAPI app in `src/web_server.py`. The major ones:

| Router file | Covers |
|---|---|
| `sessions.py` | Session CRUD — create, list, start/stop, rename, send/fetch messages |
| `session_runtime.py` | Live session controls — restart, reset, model switch, permission mode, MCP toggle/reconnect, proxy logs |
| `session_routing.py` | Per-session routing info, secured with its own session-scoped bearer token |
| `core.py` | Interrupt, permission responses, root/health/auth-check utility routes |
| `projects.py` | Project (Legion) CRUD, reordering, session-within-project ordering |
| `legion.py` | Comm timeline, minion hierarchy, sending comms, creating minions |
| `fleet.py` | Fleet-wide emergency halt/resume across all minions in a legion |
| `schedules.py` | Cron schedule CRUD, pause/resume/cancel, execution history |
| `templates.py` | Minion template CRUD |
| `profiles.py` | Profile CRUD |
| `secrets.py` | Secrets Vault CRUD and resolution |
| `mcp.py` | Global MCP server config CRUD (STDIO/SSE/HTTP) |
| `provider_catalog.py` | Provider catalog CRUD (models/endpoints for the LiteLLM proxy) |
| `proxy.py` | Per-session Docker proxy status |
| `config.py` | App-level config get/update |
| `permissions.py` | Effective-permissions preview for a working directory |
| `queue.py` | Per-session message queue (enqueue, cancel, requeue, pause) |
| `files.py` | Session file upload/list/delete |
| `filesystem.py` | Server-side directory browsing (for path pickers) |
| `diff.py` | Session git diff summary/content |
| `edit_history.py` | Session edit-history endpoint |
| `archives.py` | Session archive endpoints |
| `analytics.py` | Token usage / cost analytics and pricing |
| `audit.py` | Audit log querying |
| `poll.py` | HTTP long-polling endpoints the frontend uses instead of a persistent WebSocket for most updates |
| `skills.py` | Skill sync |
| `system.py` | System status — secrets backend, Docker availability, git status/branches/commits, server restart |

## See also

- [[Network Access & Security]]
- [[Core Concepts]]
- [[MCP Servers]]
- [[Settings Reference]]
