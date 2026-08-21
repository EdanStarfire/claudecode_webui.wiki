# Core Concepts

This page defines the vocabulary the rest of the wiki assumes you already have. Get these distinctions straight first — especially **minion vs. subagent** — and everything else in the app will make a lot more sense.

## A session is a minion. There is no meaningful difference.

In this app, "session" and "minion" refer to the same underlying object. A minion is not a special kind of session, an upgraded session, or a session running in some different mode — it's just the word used when talking about a session in its role as a participant in a Legion hierarchy.

That framing used to be different: earlier in the project's history, sessions and minions were tracked as separate concepts, and there was a real "is this a Legion project" flag. That's gone. The current data model consolidated them deliberately — every project's session list *is* its minion roster, and the internal `is_minion` distinction was removed outright. Concretely, in the source:

> "Legions are ProjectInfo (all projects support minions)... All sessions are minions (`is_minion` field removed)."

So when you see "minion" used in the UI (minion hierarchy panels, minion templates, minion-to-minion comms) and "session" used elsewhere (session list, session config, session restart), you're looking at the same objects through two different lenses — one emphasizing its place in a hierarchy, one emphasizing it as a single conversation you're driving.

## There is no "normal project" vs. "Legion project"

Every project works exactly the same way under the hood. There is no separate project type, no feature flag, and no upgrade path from "regular" to "Legion-enabled" — that capability is just always present. A project that happens to contain one lone session and a project orchestrating fifty interlinked minions are running on identical machinery.

The only real variable is **usage pattern**, not architecture: whether a session chooses to spawn children (and how those children are wired up — roles, hierarchy shape, communication patterns) is a decision made per-session, at runtime, not a project-level setting you flip in advance. You can start a project with a single session and have it spawn a legion three prompts later; you can never spawn anything and just use one session as a plain chat interface indefinitely. Both are the same product doing the same thing, just used differently.

## Minions vs. subagents — these are genuinely different things

This is the single most common point of confusion in the app's terminology, because both words describe "an agent that isn't the one you're directly looking at." They operate at completely different levels and are implemented by entirely different mechanisms.

### Minion (Legion-level)

A **minion** is a top-level session — a first-class object in the app's project/session model, with its own ID, its own persisted conversation history, its own config, and its own entry in the UI's session list. Minions are created by *spawning a new session* (via a template, from the UI, or by another minion calling a Legion spawn tool), and they communicate with each other through **structured comms** — typed messages (`task`, `question`, `report`, `info`, `halt`, `pivot`, etc.) that get injected directly into the target minion's active conversation. A minion can be:

- created by a user, or spawned by another minion (its "parent")
- messaged by, and message, any other minion in the hierarchy (ancestors, descendants, siblings)
- reparented, paused, halted, resumed, and disposed independently
- given its own model, permissions, Docker isolation, MCP servers, and system prompt

**Example:** You're running a "coordinator" session. You have it spawn a "researcher" minion and a "writer" minion. The coordinator sends the researcher a `task` comm ("investigate X"), the researcher works independently in its own conversation for a while, then sends the coordinator a `report` comm with its findings. Three separate sessions, three separate conversation histories, all visible independently in the session list.

### Subagent (SDK/session-level)

A **subagent** is not a session at all. It's the Claude Agent SDK's own `Task` tool mechanism: a nested agent that a single session spawns *within its own conversation* to go off and do a scoped piece of work (e.g. "search the codebase for X and summarize"), then reports back into that same conversation turn. It has no independent session ID, no separate entry in the project/session list, and no ability to message other minions — it exists entirely inside the lifecycle of the one session that spawned it, tracked via `task_started` / `task_progress` / `task_notification` / `task_updated` lifecycle frames on that session's own event stream.

**Example:** Inside your "researcher" minion's single conversation, the SDK itself decides to fire off a background `Task` to grep through a large repo while the main conversation keeps going. That's a subagent. It shows up as a card in that one session's timeline (rendered by `SubagentTimeline` in the UI) — not as a new entry in your minion hierarchy.

### The distinction, side by side

| | Minion | Subagent |
|---|---|---|
| Level | Legion (project/session) | Single session's own conversation |
| Spawned via | New session creation (template/UI/Legion spawn tool) | SDK `Task` tool, invoked mid-conversation |
| Has its own session ID / history | Yes | No |
| Appears in the session/minion list | Yes | No — appears as a timeline card inside its parent session |
| Communicates via | Structured comms (task/question/report/halt/pivot/...) | Returns its result inline into the spawning session's own conversation |
| Can itself spawn minions | Yes (minions can create their own child minions — "turtles all the way down") | No — it's bounded by the spawning session's own subagent depth/count limits |

If you remember one sentence from this page, make it this: **a minion is a sibling session in the Legion hierarchy; a subagent is a nested worker inside one session's own conversation.** They are unrelated mechanisms that happen to share the general shape of "an agent doing work I'm not directly watching."

## Projects

A **project** is the container for sessions/minions — tied to a working directory, holding an ordered list of session IDs, and providing the hierarchy/expansion state shown in the UI. As covered above, every project is Legion-capable by default; there's nothing special to enable.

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
