# Working with Subagents

**Subagents** here means the Claude Agent SDK's own built-in `Task`/`Agent` tool — an agent within a single session spawning a short-lived, parallel worker to go off and do a chunk of work, then report back. This is a completely different mechanism from a **Legion minion**, which is a brand-new, independent *session* (its own `session_id`, its own message history, its own lifecycle) spawned via the `spawn_minion` MCP tool. See [[Core Concepts]] for the full terminology breakdown; this page assumes you already know which of the two you mean.

The practical distinction:

| | SDK Subagent (`Task`/`Agent`) | Legion Minion (`spawn_minion`) |
|---|---|---|
| Creates a new session? | No — runs inside the parent's session | Yes — a full new session with its own `session_id` |
| Visible in the session list? | No | Yes |
| Has its own permission mode / model / working directory? | Shares the parent's | Independently configurable |
| Communicates via | Return value passed back to the parent turn | `send_comm` messages, own message queue |
| Rendered as | A gutter chip + inline timeline inside the parent session's message list | A separate row in the session list / hierarchy view |
| Covered by | This page | [[Minion Hierarchies & Communication]] |

If you're looking for how to have one agent delegate to a whole separate, independently-addressable agent, you want minions, not this page.

## The persistent subagent gutter

When a session's agent launches a subagent, a chip appears in a thin, always-present gutter running down the left edge of the message list (`SubagentGlobalGutter.vue`, mounted once per session view — not per-message). Each chip represents one "leg": one continuous run of one subagent instance, keyed by `(task_id, legIndex)`.

Key properties of the gutter:

- **Every leg gets a lane, running or retired.** A completed, failed, or stopped leg's chip doesn't disappear — it stays clickable for as long as you're scrolled anywhere between that leg's launch point and its terminal point in the history.
- **Sticky pinning**: a lane's chip uses CSS `position: sticky` with both `top` and `bottom` set, so it pins to the top of the viewport while you scroll forward through the span it covers, and to the bottom while scrolling backward — purely native scroll behavior, no JS scroll-direction detection.
- **Concurrent/overlapping legs stack** into side-by-side lanes via interval partitioning over each lane's actual pixel span (`assignGutterSlots`) — this is a real geometric layout pass, not a live claim/release registry, specifically so two legs that overlapped in time still stack correctly no matter where you've scrolled back to.
- **Needs-attention styling**: a chip gets a highlighted ring if that subagent has an open (unresolved) permission request anywhere in its transcript.
- Clicking a chip toggles that leg's transcript open/closed, scrolling it into view if needed.

## Leg states

A leg's primary anchor row (in the main timeline, at the point it was launched) is one of:

- **launch** — the first `Task`/`Agent` call for this subagent instance
- **resumed** — a later resumption of a previously-idle subagent (dispatched via a `SendMessage`-style call rather than a fresh `Task` call — so it carries a summary/message instead of a description/prompt, and the anchor UI falls back to those fields)
- **permission-needed** — an extra row shown beneath the primary anchor while the leg has an open permission request
- **completed** (with a status badge of `completed`, `failed`, or `stopped`) — injected into the main timeline at its actual chronological end position, not glued to the launch row, so a lane's visible length in the gutter genuinely reflects how much happened in between
- **orphaned** — if the parent session was interrupted/reset/terminated before a terminal frame ever arrived for the leg, it's shown as "Interrupted before this leg completed" / `stopped`, and its gutter lane is released rather than treated as running forever

## Per-leg expandable transcripts

Expanding a leg (`SubagentLegTranscript.vue`) shows, in true chronological order (not grouped by type):

- **Prompt** — the text the subagent was launched/resumed with, collapsed by default with a character count; long prompts (>500 chars) get a "View Full" link rather than being dumped inline.
- **Interleaved narration and tool calls** — the subagent's own thinking/text output interleaved with its own tool calls in the order they actually happened (so commentary reads correctly relative to the tool use it's actually about), using the same `ActivityTimeline` component described in [[Tool Call Visualization]] for the tool-call portions. A leg can have multiple separate tool-call runs if narration interrupts it partway.
- **Result** — the subagent's final output (or error, styled distinctly), collapsed by default with its own "View Full" link if long.
- While a leg is still running and hasn't produced any events yet, a "Working..." placeholder shows instead of an empty transcript.

## How this differs from a Legion minion spawn

A subagent leg lives entirely inside its parent's message store — there's no new `SessionInfo`, no new entry in the session list, no independent permission-mode/model/working-directory, and no lifecycle of its own beyond "running" → some terminal status. It cannot itself spawn a Legion minion's children or be addressed by `send_comm` — it's scoped to the single parent turn/session that launched it. If what you actually need is a durable, independently schedulable, independently configurable child agent that shows up as its own session — that's a Legion minion via `spawn_minion`, covered in [[Minion Hierarchies & Communication]], not this feature.

## See also

- [[Core Concepts]] — full disambiguation of sessions, minions, subagents, and legions
- [[Tool Call Visualization]] — the shared timeline component subagent transcripts reuse
- [[Minion Hierarchies & Communication]] — the actual multi-session orchestration layer
- [[Sessions]] — the session lifecycle a subagent's parent session follows
