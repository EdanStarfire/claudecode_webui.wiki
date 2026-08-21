# Tool Call Visualization

Every tool call a session's agent makes — file reads, edits, bash commands, MCP tool calls, subagent launches — renders inline in the message list as part of an **activity timeline**. This page covers what you're looking at and how to interact with it. For the developer-facing catalog of per-tool handler components (what renders the parameters/results for `Read` vs `Edit` vs `Bash`, etc.), see `TOOL_HANDLERS.md` in the repo root — this page is the "what does this mean" companion to that "how do I build one" reference.

## Tool call pills

Tool calls for a message render as a vertical stack of compact pills (`ActivityTimeline.vue` → `TimelineNode.vue`), one per tool call, sorted chronologically. Each pill's left border color reflects its current status:

- `pending` — call made, not yet executing
- `executing` — actively running
- `permission_required` — blocked waiting on a permission decision
- `completed` — finished successfully
- `error` — failed (including a denied permission)
- `orphaned` — the call was interrupted (session stopped/reset) before it ever got a terminal result, so no further update will ever arrive for it

## Expanding a tool's detail panel

Click a pill to expand its detail panel — parameters, results, and (if applicable) the permission prompt — **directly beneath that pill**, not appended to the end of the list. Only one detail panel is open at a time per timeline; clicking another pill collapses the first and opens the new one in its place. (This inline-beneath-the-clicked-pill behavior replaced an earlier design where detail panels always rendered at the end of the list.)

Two behaviors are automatic, not manual:

- **Auto-expand on permission need**: if any tool in the timeline enters `permission_required`, that tool's pill is auto-expanded (and, if auto-scroll is enabled, scrolled into view) so you don't have to go hunting for it.
- **Auto-collapse on resolution**: once that auto-expanded permission is resolved (approved/denied from anywhere), the panel auto-collapses again — but only if the expansion was the automatic kind; a panel you expanded manually stays open.

Expansion state is preserved across scroll — because the message list is virtualized (only rows near the viewport actually render, for performance on long sessions), a row you expanded and then scrolled away from would otherwise "forget" it was expanded when it unmounts and remounts on scroll-back. Expansion state is tracked centrally instead of per-component so it survives that remount.

## Permission prompts: inline record vs. floating queue

Permission handling is deliberately split into two different surfaces:

- **Inline record** (`PermissionPrompt.vue`, lives inside a tool's expanded detail panel) — the permanent record of that specific tool call's permission decision: what was requested, the SDK's suggested rule updates (with editable/checkable rule suggestions), the decision made, and any reasoning. This is where `AskUserQuestion`-type prompts render their actual question UI too. It only shows up when you've expanded that particular tool's pill.
- **Floating permission queue** (`PermissionQueue.vue`) — a session-wide, always-visible surface for *every currently open* permission request across the whole session (including ones raised inside subagent legs), independent of whether you happen to have that tool's card expanded. On desktop it's a corner card stack (with a minimize toggle); on mobile it's a floating action button with a badge count that opens a bottom sheet. It's mounted once per session view, not per-message.

The floating queue lets you approve or deny from anywhere without navigating to where the tool call actually is in the conversation; each card also has a "view" action that jumps you to the tool's actual position in the message list (handling both virtualized-list navigation and, for subagent permissions, expanding the relevant subagent leg first). Both surfaces ultimately call the same approve/deny path — there's no divergent behavior between resolving a permission inline vs. from the floating queue.

## Where subagent tool calls fit in

Tool calls made by a Task/Agent-tool subagent render inside that subagent's own expandable transcript, not mixed into the main timeline — see [[Working with Subagents]] for the gutter/leg/transcript mechanics. The floating permission queue still surfaces permissions raised inside a subagent leg, tagged so "view" expands the correct leg.

## Full tool-handler catalog

Each tool type (`Read`, `Edit`, `Write`, `Bash`, MCP tools, etc.) has a dedicated Vue component controlling exactly how its parameters and results are rendered — diff views for edits, syntax-highlighted output for reads, etc. That catalog, plus how to add a handler for a new tool, is documented in full in `TOOL_HANDLERS.md` at the repo root. Read this wiki page for what the UI means as an end user; read that file if you're building or modifying a handler.

## See also

- [[Working with Subagents]] — how subagent tool calls and their own permission prompts render
- [[Permissions]] — permission modes and rule semantics referenced by the prompt UI
- [[Sessions]] — session states that gate whether tools can even run
- [[Resources & File Browsing]] — where tool-registered files/images end up
