# Sessions

A **session** is the core unit of work in claudecode_webui: one Claude Agent SDK conversation, with its own working directory, permission mode, model, tool configuration, and message history. Everything else in the product - minion hierarchies, schedules, queued messages, resources, subagents - hangs off a session.

This page covers the session lifecycle itself. For the multi-agent orchestration layer built on top of sessions, see [[Minion Hierarchies & Communication]] and [[Fleet Controls]].

## Sessions are minions - there's only one primitive

Internally, every session is a "minion" record (`SessionInfo` in `src/session_manager.py`), whether or not it was ever involved in any multi-agent activity. A session you create by hand from the UI and a session spawned by another agent via the Legion `spawn_minion` MCP tool go through the **exact same** `SessionManager.create_session()` call. The only difference is a few extra fields:

- `parent_overseer_id` - set when a session was spawned by another session, `None` for user-created sessions
- `overseer_level` - hierarchy depth (`0` for anything you create directly, `1` for its children, `2` for grandchildren, etc.)
- `is_overseer` - flips to `true` the moment a session spawns at least one child
- `can_spawn_minions` - if `False`, Legion's spawn tools aren't attached to that session at all (a "leaf" minion)

There is no separate "minion mode" a session switches into. A session becoming a parent (an "overseer") is just this same session primitive being reused by another feature - the Legion MCP tools (`spawn_minion`, `send_comm`, `dispose_minion`, etc.) are simply exposed to any session whose config allows spawning. If you're orchestrating multiple sessions as a fleet, or want the mechanics of parent/child communication and disposal, see [[Minion Hierarchies & Communication]] - this page only covers the lifecycle of a single session.

## Session states

`SessionState` (`src/session_manager.py`) is a strict enum - a session is always in exactly one of these:

| State | Meaning |
|---|---|
| `created` | Session record exists (config, working directory, etc.) but the SDK has never been started. |
| `starting` | `start_session()` was called; waiting for the SDK to finish initializing. |
| `active` | SDK is connected and ready to receive messages. |
| `paused` | Used internally while a permission prompt is outstanding, or reached via explicit pause. |
| `terminating` | Transient state while cleanup runs during termination. |
| `terminated` | SDK disconnected; session can be restarted from here. |
| `error` | Something went wrong (failed start, SDK crash, etc.); requires user intervention - automated flows (like the queue processor) will not touch a session in this state. |

A few state groupings the backend relies on:

- **Startable** (`start_session()` will accept): `created`, `paused`, `terminated`
- **Runnable** (already up or coming up): `active`, `starting`
- **Auto-start eligible** (queue processor / scheduler will silently start these): `created`, `terminated`
- **Stopped** (not doing anything right now): `created`, `paused`, `terminated`, `error`

## Starting, stopping, and resuming

There's no separate "resume" endpoint - starting a session that happens to already have history (state `terminated` or `paused`) is exactly the same call as starting a brand-new one (state `created`). The SDK reconnects using the same `claude_code_session_id` and picks up where the conversation left off.

- **Start**: transitions `created`/`paused`/`terminated` → `starting`, then the SDK marks it `active` once its context manager finishes initializing.
- **Stop/terminate**: transitions to `terminating` → `terminated`. This disconnects the SDK cleanly; it does not delete anything.
- **Pause**: an internal state used while the session is blocked waiting on a permission decision - not something you generally trigger directly.
- **Reset**: clears the conversation history (messages, tool call state) but keeps session configuration (permission mode, allowed tools, model, working directory, etc.) intact, then restarts the SDK connection fresh. Any in-flight queue item is marked failed; pending queue items are preserved.

## Deleting and archiving

Deleting a session (`delete_session`) removes its directory and all data outright - this is permanent for the session itself. However, two flows automatically **archive** a snapshot of a session's data before it disappears, so you can still inspect it afterward:

- **Minion disposal** - when a minion is disposed (via `dispose_minion` or cascade disposal of a subtree), `ArchiveManager.archive_minion()` copies its messages, state, and resources into an archive directory along with `disposal_metadata.json` (who disposed it, why, hierarchy position, descendant count). Secrets and pure-runtime fields are scrubbed first.
- **Ephemeral schedule cleanup** - an ephemeral schedule's agent session gets archived, cleared, and terminated after each run so it's ready for its next scheduled fire (see [[Scheduling]]).

Archived snapshots are browsable from the "Deleted Agents" view per project (`GET /api/projects/{project_id}/archives/...`) even after the live session is gone, including its messages, state, and any resources it registered.

## Creating a session

A new session needs, at minimum, a working directory and a `SessionConfig` (model, permission mode, allowed tools, MCP servers, Docker/sandbox settings, etc.). Config resolves through a 3-tier cascade - profile → template → session - so most fields you don't set explicitly fall back to a template's or profile's value. See [[Templates]] and [[Profiles]] for that resolution chain, and [[Permissions]] for permission-mode semantics.

Valid `model` values are the current API aliases: `opus`, `sonnet`, `haiku`, `opusplan` (default: `sonnet`).

## The message queue

Every session has its own durable message queue (`src/queue_manager.py`), backed by an append-only `queue.jsonl` in the session directory (so it survives restarts - state is rebuilt by replaying the log). This is what lets you "send a message that gets delivered once the session is free" instead of just typing into an active conversation:

- **Enqueue** a message with `POST /api/sessions/{id}/queue-message`. Each item is `pending` until it's delivered.
- A background **`QueueProcessor`** (one asyncio loop per session with a pending queue) delivers items one at a time:
  1. If the session is `error`, the processor halts - it will not auto-recover a broken session.
  2. If the session is `created`/`terminated` (auto-start eligible), the processor starts it for you.
  3. If the item has `reset_session=True` (the default, configurable per-item or via the session's `default_reset_session` queue config), the session is reset before delivery.
  4. It waits `min_wait_seconds` (default 10s) after the session becomes active before actually sending, to avoid racing SDK startup.
  5. It sends the message, marks the item `sent`, then waits until the session has been idle (not processing, no in-flight scheduled scripts) for `min_idle_seconds` (default 10s) before picking up the next pending item.
- Items can be **cancelled** (while pending), **requeued** (re-inserted at the front after `sent`/`failed`), or bulk-cleared. Terminal-state history (`sent`/`failed`/`cancelled`) can be cleared separately from pending items via `clear_queue_history`.
- Per-session queue config (`max_queue_size`, `min_wait_seconds`, `min_idle_seconds`, `default_reset_session`) is tunable, and the whole queue can be paused (`queue_paused`) without cancelling anything - paused items just wait.

This queue is the same delivery mechanism a **schedule** uses under the hood - a cron schedule firing is really just "enqueue a formatted prompt into this session's queue." If you want messages delivered at a specific time or on a recurring cadence rather than "whenever the session is free next," see [[Scheduling]].

## See also

- [[Scheduling]] - cron and one-off delivery into a session's queue
- [[Minion Hierarchies & Communication]] - sessions spawning and communicating with other sessions
- [[Core Concepts]] - terminology overview (sessions, minions, subagents, legions)
- [[Templates]] and [[Profiles]] - where session configuration actually comes from
