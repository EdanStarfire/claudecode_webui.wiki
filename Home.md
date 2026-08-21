# Claude WebUI

Claude WebUI is a self-hosted browser interface for [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk) sessions. It wraps the SDK with a FastAPI backend and a Vue 3 frontend, so you get a persistent, mobile-friendly command center for Claude Code-style sessions — reachable from your phone, a tablet, or any browser on your network — plus a full visual activity timeline for every tool call.

Built on top of that is Legion: a multi-agent orchestration layer. This isn't a separate mode you opt into. **Every session in this app is a minion, and every project is inherently Legion-capable.** There's no "basic mode" vs "orchestration mode" toggle — a single lone session and a fleet of forty coordinating minions are running on exactly the same underlying machinery. The only thing that differs is whether you (or a minion) choose to spawn children.

## What you can do

- **Chat with a session** — the core experience: send messages, watch tool calls render as a structured timeline (file diffs, bash output, search results, task lists, and more), manage permissions, review context usage, and pick up where you left off after a restart.
- **Spawn child minions that message each other** — any session can create child sessions with their own roles, system prompts, and configuration, then send and receive structured communications (task, question, report, halt, pivot, and more) up, down, and across the resulting hierarchy — directly injected into a running conversation, not polled.
- **Schedule things** — attach cron-based schedules to a session so prompts fire automatically, optionally spinning up an ephemeral minion that runs and then disposes itself.
- **Manage reusable Library objects** — Secrets, MCP servers, provider catalog entries, and Templates/Profiles are all defined once and referenced from many sessions, instead of being copy-pasted into every session's config.

See [[Core Concepts]] for the vocabulary this all rests on — in particular, the distinction between a **minion** (a top-level session in a Legion hierarchy) and a **subagent** (the SDK's own Task-tool-spawned nested agent inside one session's conversation). These are not the same thing, and getting them confused will make the rest of the wiki confusing.

## Where to go next

- [[Installation]] — get the server running locally.
- [[Core Concepts]] — the terminology and mental model for sessions, minions, subagents, projects, and Library objects.
- [[Sessions]] — the day-to-day mechanics of working in a single session.

## See also

- [[Installation]]
- [[Network Access & Security]]
- [[Core Concepts]]
- [[Minion Hierarchies & Communication]]
