# Schedules

This page covers the **Settings → Library → Schedules** screen — a project-wide view over every schedule across every session — as a complement to [[Scheduling]], which covers what a schedule is and how to create one from within a single session. If you haven't read [[Scheduling]] yet, start there; this page assumes you know what a schedule does and focuses on managing many of them at once.

Since [[Core Concepts|sessions and minions are the same thing]], scheduling isn't a Legion-only feature scoped to overseers or hierarchies — any session can have schedules delivering it prompts on a recurring cadence, standalone or not.

## The Schedules library view

`LibrarySchedulesSection.vue` lists every schedule in the project in one place, rather than requiring you to open each session individually to see what's scheduled against it. Three grouping modes are available:

- **By Legion** — schedules grouped under the project/legion they belong to (relevant once you have more than one project)
- **By State** — grouped by `active` vs `paused`, useful for a quick "what's actually running right now" view
- **By Instance** — grouped by the target session/minion each schedule delivers prompts to

Each grouping supports **bulk pause/resume** — select a group (or the schedules within it) and pause or resume all of them in one action, rather than toggling each schedule individually. This is the fastest way to, for example, pause every schedule targeting a session you're about to do manual work in, or pause an entire project's schedules before a maintenance window.

## Field reference

| Field | Purpose |
|---|---|
| `target_session_id` | The session/minion the schedule delivers its prompt to |
| `cron_expression` | Standard cron syntax controlling when the schedule fires |
| `prompt` | The message content delivered to the target session on each fire |
| `status` | `active` or `paused` — see below |
| `last_run_at` / `last_run_status` | Most recent fire time and outcome |
| `consecutive_failures` | Tracks repeated failures for the auto-pause behavior below |

## Status model and auto-pause

A schedule's `status` is a simple two-value model: **active** or **paused**. There's no separate "error" or "disabled" state — a failing schedule is still `active` right up until it's explicitly paused, either by you or automatically.

That automatic case matters: if a schedule fails to deliver its prompt several times in a row (`consecutive_failures` crossing a fixed threshold — for example, because its target session has been deleted, or is stuck in a state that can't accept new messages), the schedule is **auto-paused** rather than left retrying indefinitely against a target that isn't going to succeed. An auto-paused schedule shows up in the `paused` grouping just like a manually paused one; resuming it manually resets the failure count and lets it resume firing on its normal cadence.

## See also

- [[Scheduling]] — what a schedule is, cron syntax, and creating/editing one from a single session
- [[Sessions]] — the target a schedule delivers prompts to
- [[Core Concepts]] — why scheduling applies uniformly to every session, not just Legion overseers
