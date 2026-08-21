# Core Concepts

This page defines the vocabulary used throughout the wiki. Four things matter most: **Session / Minion**, **Project / Legion**, **Subagents**, and **Library objects**.

## Session / Minion

A **session** and a **minion** are the same thing: one Claude Agent SDK conversation, with its own ID, working directory, permission mode, model, and message history. "Minion" is the name used when talking about a session's place in a hierarchy of other sessions; "session" is the name used when talking about it as a single conversation you're driving. Every minion is a session, and every session is a minion — one primitive, two names depending on which angle you're looking at it from.

## Project / Legion

A **project** and a **legion** are also the same underlying object — `project_id` and `legion_id` are literally the same value in the data model. "Legion" is the name used when talking about a project's minions as a coordinating hierarchy; "project" is the name used when talking about it as a working-directory-scoped container. They're two names for one thing, not two different kinds of container.

A project/legion holds a set of minions, and those minions can form parent/child hierarchies:

- Any minion can spawn other minions as its children.
- A minion with no parent sits at the root of its own hierarchy.
- A minion that has spawned at least one child is called an **overseer**.
- A single project/legion can hold any mix of standalone minions (no parent, no children) and full hierarchies (a root minion plus however many descendants it has spawned) side by side — there's no requirement that every minion in a project belong to the same tree.

Whether a project ends up with one lone session or a deep multi-level hierarchy of minions is entirely a runtime decision. Nothing about the project itself changes to "enable" hierarchy — any minion can spawn a child at any time, turning a solo session into the root of a whole tree three prompts later if that's what you need.

## Minions vs. subagents

Both words describe "an agent that isn't the one you're directly looking at," but they operate at completely different levels, via entirely different mechanisms.

### Minion (Legion-level)

A **minion** is a top-level session — a first-class object in the app's project/session model, with its own ID, its own persisted conversation history, its own config, and its own entry in the UI's session list. Minions are created by *spawning a new session* (via a template, from the UI, or by another minion calling a Legion spawn tool), and they communicate through **structured comms** — typed messages (`task`, `question`, `report`, `info`, `halt`, `pivot`) injected directly into the target minion's active conversation. A minion can be:

- created by a user, or spawned by another minion (its "parent")
- messaged by, and message, any other minion in its hierarchy (ancestors, descendants, siblings)
- reparented, paused, halted, resumed, and disposed independently
- given its own model, permissions, Docker isolation, MCP servers, and system prompt

**Example:** You're running a "coordinator" session. You have it spawn a "researcher" minion and a "writer" minion. The coordinator sends the researcher a `task` comm ("investigate X"), the researcher works independently in its own conversation for a while, then sends the coordinator a `report` comm with its findings. Three separate sessions, three separate conversation histories, all visible independently in the session list.

### Subagent (SDK/session-level)

A **subagent** is the Claude Agent SDK's own `Task` tool mechanism: a nested agent that a single session spawns *within its own conversation* to go off and do a scoped piece of work (e.g. "search the codebase for X and summarize"), then reports back into that same conversation turn. It has no independent session ID, no separate entry in the project/session list, and no ability to message other minions — it exists entirely inside the lifecycle of the one session that spawned it, tracked via `task_started` / `task_progress` / `task_notification` / `task_updated` lifecycle frames on that session's own event stream.

**Example:** Inside your "researcher" minion's single conversation, the SDK itself fires off a background `Task` to grep through a large repo while the main conversation keeps going. That's a subagent. It shows up as a card in that one session's timeline (rendered by `SubagentTimeline` in the UI) — not as a new entry in your minion hierarchy.

### The distinction, side by side

| | Minion | Subagent |
|---|---|---|
| Level | Legion (project/session) | Single session's own conversation |
| Spawned via | New session creation (template/UI/Legion spawn tool) | SDK `Task` tool, invoked mid-conversation |
| Has its own session ID / history | Yes | No |
| Appears in the session/minion list | Yes | No — appears as a timeline card inside its parent session |
| Communicates via | Structured comms (task/question/report/halt/pivot/...) | Returns its result inline into the spawning session's own conversation |
| Can itself spawn minions | Yes (minions can create their own child minions) | No — bounded by the spawning session's own subagent depth/count limits |

If you remember one sentence from this page, make it this: **a minion is a sibling session in a project's hierarchy; a subagent is a nested worker inside one session's own conversation.**

## Templates and Profiles

These are reusable **configuration** objects, covered in full in the Templates and Profiles sections of the wiki — this is just enough to place them correctly:

- A **Profile** is a reusable chunk of configuration scoped to one settings area (e.g. model, permissions) — a named, savable slice of config you can apply across many templates or sessions.
- A **Template** is a reusable configuration bundle used when creating a minion — it can reference Profiles by area, and adds its own fields on top (role, description, capabilities, system prompt, watchdog settings, etc.).

Configuration resolves through a 3-tier chain: **Profile → Template → Session**, each layer able to override the one before it. A session's final effective config is Profile values, overridden by whatever the Template sets, overridden by whatever's set directly on the session itself.

## Library objects vs. per-session state

A recurring pattern in the app is the split between things defined **once and referenced from many places** ("Library" objects) versus state that's **ephemeral and local to one session**:

- **Secrets** (the Secrets Vault) — named credentials stored in the OS keyring, referenced by name from sessions/proxy config rather than pasted into each session.
- **MCP Servers** — global server configurations (STDIO/SSE/HTTP) stored once and attached ("injected") into whichever sessions need them.
- **Providers** — entries in the provider catalog (models, endpoints, credentials-by-reference) that sessions/templates can point at instead of hardcoding provider details.
- **Schedules** — cron-based definitions that deliver prompts to a session on a recurring basis, independent of any single conversation turn.

All four live outside any individual session's own conversation state and are managed centrally, then referenced from wherever they're needed. Contrast this with things like a session's live conversation history, its current permission decisions, or its in-flight subagent tasks — those are inherently per-session and not shared.

## See also

- [[Sessions]]
- [[Minion Hierarchies & Communication]]
- [[Working with Subagents]]
- [[Templates]]
- [[Profiles]]
