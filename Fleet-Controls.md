# Fleet Controls

Once a project has more than one session running, the Project Overview page (`frontend/src/components/project/ProjectOverview.vue`) exposes two bulk operations in its header toolbar: **Stop All** and **Resume Sessions**. Both act on every session belonging to that one project - there's no cross-project "stop everything on the server" control in the current codebase.

## Stop All

Button flow: `Stop All` → inline confirmation (`Stop N sessions?`) → `Confirm Stop All`.

Confirming calls:

```
POST /api/legions/{project_id}/halt-all
```

defined in `src/routers/fleet.py`, which delegates to `LegionCoordinator.emergency_halt_all()` (`src/legion/legion_coordinator.py`). That method:

- Fetches every session belonging to the project.
- Skips any already in `TERMINATED` state (not counted, not retried).
- **Terminates** every remaining session - regardless of state (`ACTIVE`, `PAUSED`, `CREATED`, etc.) - in parallel via `asyncio.gather`.
- Returns `stopped_session_ids`, `failed_sessions` (with error messages), and `total_sessions`.

This is a real termination, not a pause-in-place interrupt (contrast with the `halt` `interrupt_priority` on a single comm - see [[Minion Hierarchies & Communication]] - which stops a session's current turn without ending the session).

The frontend then:
- Records which of the stopped sessions were actively mid-task (`is_processing`) at the moment of the halt, so Resume can treat them differently later.
- Adds the stopped session IDs to a per-project "stopped set" kept in browser `sessionStorage` (not server state) so the Resume button knows what's eligible.
- Shows a toast with the outcome; if some sessions failed to stop, you can click Stop All again to retry just the remainder.

## Resume Sessions

The **Resume Sessions** button is only enabled when there's a non-zero stopped count for the project (tracked from the `sessionStorage` set above, pruned against currently-known sessions). Clicking it opens an inline confirmation with two editable fields, pre-filled from app-level defaults:

- **Batch size** - how many sessions to resume per batch.
- **Delay** - seconds to wait between batches.

Confirming triggers client-side orchestration entirely inside `ProjectOverview.vue` - it does **not** call the legacy `POST /api/legions/{id}/resume-all` endpoint. For each stopped session:

- If it was mid-task when stopped, it's resumed by enqueuing a canned message ("Your session was stopped using an emergency stop feature... continue it now...") via the message queue.
- Otherwise, it's just restarted directly (`sessionStore.startSession`).

Sessions are processed in sequential chunks of `batchSize`, using `Promise.allSettled` within each chunk (so failures don't block the rest of the chunk), waiting `delaySeconds` between chunks (skipped after the last chunk, and skipped entirely if delay is `0`). This batching/throttling exists specifically so a large stopped fleet doesn't fire dozens of concurrent session starts/enqueues at once.

On completion:
- Successfully-resumed sessions are cleared from the stopped set.
- Failed ones remain in the stopped set so Resume can be retried for just those.
- A toast reports how many succeeded/failed.

### The backend `resume-all` endpoint still exists, but isn't used by the UI

`POST /api/legions/{legion_id}/resume-all` (`src/routers/fleet.py` → `LegionCoordinator.resume_all()`) sends a plain `"continue"` message to every `ACTIVE` minion in the project. Its own docstring notes it was **superseded by the frontend batching flow described above** and is kept only for backward compatibility / API completeness - it doesn't do the "was mid-task vs. was idle" distinction or any batching/delay.

## Configuring the defaults (Settings → Features)

App-wide defaults live in `src/config_manager.py`'s `FeaturesConfig`:

```python
resume_batch_size: int = 10             # Issue #1733
resume_batch_delay_seconds: int = 5     # Issue #1791
```

These are editable in the UI at **Settings → Features** (`ApplicationFeaturesSection.vue`, rendered via `FeaturesTab.vue`), saved through `PUT /api/config`, and stored server-side alongside the rest of the app config - see [[Settings Reference]]. The Features tab's own help text: "Default pause (seconds) between resume batches, after each batch's launches settle and before the next batch starts (default: 5, minimum: 0 = no delay). Can be overridden per-operation at the confirm step."

When the Settings page loads or saves, it also pushes the current values into the frontend's UI store (persisted to `localStorage`), which is what pre-fills the batch size/delay inputs shown in the Resume Sessions confirmation on Project Overview.

**Per-operation override:** the batch size and delay shown in that confirmation are plain editable number inputs - changing them there only affects that one Resume click. It does not write back to the app-level `resume_batch_size` / `resume_batch_delay_seconds` config; to change the default for all future operations, use Settings → Features.

## Naming note

The backend module implementing these two endpoints is named `src/routers/fleet.py` ("Fleet control endpoints: halt-all, resume-all"), but both routes are scoped per project: `/api/legions/{legion_id}/halt-all` and `/api/legions/{legion_id}/resume-all`. There is no distinct, separately-routed global endpoint that halts or resumes sessions across every project on the server - "fleet" here means the fleet of sessions/minions within one project, not the whole server.

## See also

- [[Minion Hierarchies & Communication]] - the `halt`/`pivot` interrupt priorities for targeting a single minion instead of the whole project
- [[Sessions]] - starting, stopping, and the lifecycle states referenced above (`ACTIVE`, `PAUSED`, `CREATED`, `TERMINATED`)
- [[Settings Reference]] - where `resume_batch_size` and `resume_batch_delay_seconds` live alongside other app config
- [[Core Concepts]] - minions vs. subagents, and how projects relate to "legions" in the code
