# Scheduling

Scheduling delivers a prompt (or runs a script) into a session's message queue on a cron cadence, or one-off via a manual trigger. It's implemented once in `SchedulerService` (`src/legion/scheduler_service.py`) and works identically for every session in a project — there's no special "schedulable" session type. The `legion_id` used throughout the scheduling API and code is just the project ID; `create_schedule`/`list_schedules`/etc. are validated against `validate_project_exists(legion_id)`, and any session (`minion_id`) inside that project can be the target. Whether that session has ever spawned children, been spawned by another session, or is a completely standalone solo session makes no difference — scheduling isn't gated to Legion overseers/minions in any special sense, it's a universal per-project, per-session feature.

This page covers attaching and using a schedule against a session. For the reusable schedule object's full field/config reference, see [[Schedules]].

## How it fires

A background loop (`SchedulerService._tick`, every 30 seconds) checks every `active` schedule in every project. When a schedule's `next_run` timestamp has passed:

- **Prompt schedules** (`schedule_type: "prompt"`) format the schedule's prompt as `**[Scheduled Task: <name>]**\n\n<prompt>` and call `SessionCoordinator.enqueue_message()` against the target session — exactly the same queue described in [[Sessions]]. If the session is stopped, it's auto-started first; if `reset_session` is set on the schedule, the session is reset before the prompt lands.
- **Script schedules** (`schedule_type: "script"`) auto-start the target session, run a shell command (`docker exec` for Docker-enabled sessions, direct host execution otherwise) with template variables (`{session_id}`, `{working_dir}`, `{session_data}`) expanded, and only enqueue a message into the session if the script exits 0 with non-empty stdout — otherwise the run is recorded as `error`/`discarded` and nothing is delivered. Script runs are capped at `script_timeout_seconds` and results (stdout/stderr, capped to 64KB) are recorded per execution.
- **Ephemeral schedules** target a dedicated agent session created specifically for that schedule (`session_config` instead of `minion_id`). After each fire, the ephemeral agent is monitored for idle, then archived + cleared + terminated automatically — leaving it ready, but dormant, for its next scheduled fire. This is how you get a periodic "spin up, do a bounded task, disappear" agent instead of a persistent one.

Schedules attaching to an already-`active`/`starting` ephemeral agent are skipped for that tick (not queued twice) — the fire is simply pushed to the next cron window.

## Creating a schedule

`POST /api/legions/{project_id}/schedules` with:

- `name`, `cron_expression`, and either `prompt` (for `schedule_type: "prompt"`) or `script_command` (for `"script"`)
- `minion_id` — the target session for a permanent schedule, **or** `session_config` — a session config blob used to spin up a dedicated ephemeral agent up front
- `reset_session` (bool, default `False`) — reset the target session before delivering each fire
- `max_retries` (default 3) and `timeout_seconds` — retry/timeout behavior
- `repeat_count` (optional) — cap total fires; once `fire_count` reaches this, the schedule auto-deletes itself
- `script_timeout_seconds` — wall-clock kill timer, script schedules only

One of `minion_id` or `session_config` is required; you can't create a schedule with neither.

## Cron syntax

Cron expressions are standard 5-field (`minute hour day-of-month month day-of-week`), validated with `croniter.is_valid()` — anything `croniter` accepts is accepted (ranges, steps, lists, `*`). Invalid expressions are rejected at creation/update time with a 400. `next_run` is computed against the server's local timezone (`datetime.now().astimezone()`), not UTC — keep that in mind if your host and your expectations differ on timezone.

## Pause, resume, delete

- **Pause** (`POST .../schedules/{id}/pause`) stops future fires without deleting the schedule; only valid from `active`.
- **Resume** (`POST .../schedules/{id}/resume`) recalculates `next_run` from the cron expression and resets `failure_count`; only valid from `paused`.
- Repeated failures beyond `max_retries` auto-pause a schedule (`next_run` cleared) — it needs to be explicitly resumed once you've fixed whatever was failing. Failures back off exponentially (60s, 120s, 240s, ...) between retries before that happens.
- **Delete** removes the schedule entirely. If it was an ephemeral schedule, pass `delete_agent=true` to also delete its dedicated agent session — otherwise the (now schedule-less) agent session is left behind.
- Deleting a session cascades to delete all schedules that targeted it (`delete_schedules_for_minion`).

## Run Now

Every schedule row has a manual trigger: `POST /api/legions/{project_id}/schedules/{schedule_id}/run-now`. It reuses the normal fire logic (`trigger="manual"` instead of `"cron"` in the execution record) but explicitly does **not** recalculate `next_run` — running a schedule early doesn't shift its regular cron cadence. For an ephemeral schedule, Run Now is rejected with a 409 if the agent is currently `active`/`starting` (it won't stack a second run on top of one already in flight).

## Execution history and metrics

Every fire — cron or manual, prompt or script — appends a `ScheduleExecution` record to `schedule_history.jsonl` (status: `queued`, `delivered`, `discarded`, `failed`, `timeout`, `retry`, `error`; for scripts also exit code and capped stdout/stderr). Aggregate lifetime metrics (total runs, total errors, consecutive errors, last success/error time) are tracked separately in `schedule_metrics.json` and never pruned even as history rotates out.

## Schedule object vs. attaching it to a session

The **Schedule** itself (cron expression, prompt/script body, retry policy, execution history) is a reusable library object — see [[Schedules]] for its full field reference, status model, and metrics. This page's concern is the session-attachment side of that object: which session it targets, how reset interacts with delivery, and how firing turns into a queued message on that specific session. In practice, most of what you'll do day to day is create a schedule pointed at an existing session and let it enqueue prompts on a cadence — the delivery mechanics are identical to manually queuing a message (see [[Sessions]]), just triggered by cron instead of by you.

## See also

- [[Sessions]] — the message queue that scheduled prompts land in
- [[Schedules]] — full Schedule object reference
- [[Minion Hierarchies & Communication]] — spawning the sessions schedules often target
- [[Fleet Controls]] — managing many scheduled sessions at once
