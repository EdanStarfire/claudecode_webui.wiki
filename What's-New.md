# What's New

This page is a snapshot, not a live feed - it will drift out of date. For the authoritative, complete history, go to:

- **[GitHub Releases](https://github.com/EdanStarfire/claudecode_webui/releases)** - one release per tagged version (`v1.0.0` through the current `v1.5.0`), each linked from `CHANGELOG.md`.
- **`CHANGELOG.md`** in the repo root - the full [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)-format history, grouped by version and area.

## Recent highlights

A few of the more significant changes from the current release (**1.5.0**) and the one before it, each in one line - see `CHANGELOG.md` for the full entry list and issue numbers behind each:

- **Redesigned message list with virtual scrolling** - full-bleed accented row layout, and only messages near the viewport actually render, so scrolling and typing stay smooth regardless of how large a session gets.
- **Floating permission queue** - permission requests now surface in a decoupled floating stack (desktop corner, mobile FAB + sheet) instead of only inline in the message record, so you can act on them without hunting through the transcript.
- **Per-leg subagent timeline** - concurrent subagents render as a persistent gutter with their own causal timeline and full transcript, instead of interleaving into the main conversation.
- **Automatic timestamp injection** - user messages can carry an injected timestamp (per-profile/template/session, "every message" or "once per day", configurable timezone), applying to live, queued, and scheduled messages alike.
- **In-app notification tray** - a global tray for actionable events, backed by native browser/OS notifications alongside the existing sound alerts.

## Earlier

1.4.0 and 1.3.0 focused heavily on Legion/session reliability fixes (streaming dedup, reparent-cycle detection, MCP stale-config pruning) and observability additions (hook events surfaced in the parent session, Emergency Stop All / Resume All, pre-compaction history distillation). See `CHANGELOG.md` for the full list.

## See also

- [[Core Concepts]]
- [[Contributing & Development]]
