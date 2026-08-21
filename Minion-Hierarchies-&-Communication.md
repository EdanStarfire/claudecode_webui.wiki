# Minion Hierarchies & Communication

Every session in claudecode_webui is a **minion** — a full Claude Agent SDK session with its own history, state, and tools. Any minion can spawn other minions as children and exchange structured messages with them. This isn't a special "mode" a project opts into: the underlying MCP tools that make this possible (`spawn_minion`, `send_comm`, `dispose_minion`, `reparent_minion`, `search_capability`, `list_minions`, `get_minion_info`, `update_expertise`, `list_templates`) are attached to a session by default. The moment a project has more than one session, these tools are what let them collaborate.

This page covers minion-to-minion orchestration. For the difference between a **minion** (its own SDK session, its own row in the project's session list) and an SDK **subagent** (an ephemeral sub-task spawned *inside* a single session via the SDK's own Task tool, with no independent lifecycle of its own), see [[Core Concepts]] and [[Working with Subagents]]. This page is entirely about minions.

## Prerequisite: `can_spawn_minions`

Each session has a `can_spawn_minions` flag (default `True`). When true, the session's SDK gets a `legion` MCP server (tools show up as `mcp__legion__*`) wired to its own session ID. Set it to `False` when creating a session to produce a leaf minion — one that can still receive comms and be spawned by others, but can't itself spawn or manage children. There's no per-project switch for this; it's a per-session property.

## Spawning children

A minion spawns a child with the `spawn_minion` MCP tool. The spawning minion becomes the new minion's overseer (parent).

```
spawn_minion(
  name="Helper",
  role="...",
  system_prompt="...",
  template_name="Code Expert",     # optional but recommended
  working_directory="/path",        # optional, e.g. a git worktree
  sandbox_enabled=true,             # optional, OS-level sandboxing, default false
  parent_name="TeamLead"            # optional, see "Multi-level hierarchies" below
)
```

Key behaviors, verified against `src/legion/mcp/legion_mcp_tools.py` and `src/legion/legion_coordinator.py`:

- **A spawned minion does not start working on its own.** After `spawn_minion` returns, the parent must send it a `task` comm to actually kick off work. This is a deliberate two-step process (spawn, then instruct) so system prompts stay about identity/context, not tasks.
- **Permissions are locked down.** Minions cannot hand out ad-hoc permissions to children — that would be a privilege-escalation path. A child either gets a user-defined [[Templates]] permission set via `template_name`, or falls back to the restrictive default: `permission_mode='manual'` (prompts for every tool use) and `allowed_tools=[]`.
- **Multi-level hierarchies via `parent_name`.** By default a new minion becomes the caller's direct child. Passing `parent_name` places it under a different minion instead — but that named minion must already be the caller's descendant (or the caller itself). This is how three-plus-level trees (e.g., a lead minion with its own sub-leads) get built; there's no separate "team" object in code, just parent/child links you can nest.
- **Spawn cap.** Each project has a `max_concurrent_minions` limit (default `20`, configurable under legion settings) that bounds how many concurrent minions a project can run.

## Reorganizing the hierarchy

- `reparent_minion(subject_name, new_parent_name)` — an MCP tool a minion can call to move one of its own descendants under a different parent within its own subtree. It cannot promote a minion to the root level (only the user/API can do that), and it can't create cycles (moving an ancestor under one of its own descendants).
- The same operation is available to the user via `POST /api/legions/{legion_id}/minions/{minion_id}/reparent` (`src/routers/legion.py`), for manually reorganizing a hierarchy from the UI.

## Disposing children

`dispose_minion(minion_name, delete=False)` terminates a minion. A caller can dispose its direct children or any minion in its full descendant subtree (grandchildren, etc.) — not siblings, not a parent's other children.

- `delete=False` (default): **soft dispose**. The minion stops, but can be restarted later simply by sending it another comm (auto-start behavior, see below).
- `delete=True`: the minion's data is archived, then it's permanently removed.

## Comms: structured inter-minion messages

Minions talk to each other with `send_comm`, not by writing directly into each other's session history. A comm is a structured object (`src/models/legion_models.py::Comm`) with a summary, full content, a `comm_type`, an `interrupt_priority`, optional file attachments, and routing metadata. Comms are persisted to `data/legions/{legion_id}/timeline.jsonl` (the project's "legion timeline") and broadcast live to the UI — this is what powers the timeline/communication view. Note `legion_id` and `project_id` are the same value throughout the codebase; "legion" is just the term for a project's minion hierarchy as a whole.

```
send_comm(
  to_minion_name="Helper",
  summary="Completed auth.py refactor - 3 tests added",
  content="...",
  comm_type="task",
  interrupt_priority="none",
  attachments='["/abs/path/to/file.csv"]'   # optional, JSON array of absolute paths
)
```

### `comm_type` values

The tool accepts exactly four values (`src/legion/mcp/legion_mcp_tools.py`):

| Value | Meaning |
|---|---|
| `task` | Assign work |
| `question` | Request information |
| `report` | Provide findings / completion status |
| `info` | Non-interrupting FYI or instruction |

(Internally, `CommType` also has `thought`, `spawn`, `dispose`, `reparent`, and `system` values used for lifecycle/audit events — those aren't selectable by a minion calling `send_comm`; they're generated by the system itself, e.g. to notify a sender that delivery failed.)

### `interrupt_priority` values

This is the field that actually changes delivery behavior, verified in `CommRouter._send_to_minion()`:

| Value | Behavior |
|---|---|
| `none` (default) | Delivered as a normal message; the target processes it in its own turn, whenever it's free. |
| `halt` | The target session is interrupted immediately (its current in-flight turn is stopped). **The comm's message content is never delivered to the target's SDK session** — it's persisted to the timeline for the user to see, but the minion itself never reads it or acts on it. Use this only when a minion must stop dead, with no further action expected. |
| `pivot` | The target is interrupted immediately (current turn stopped), and then the comm's content **is** delivered as the minion's next message. Because the minion has no memory of "being interrupted" beyond what the message says, the content should explicitly tell it to abandon prior work and follow the new direction. |

`halt`/`pivot` use the SDK's own interrupt call under the hood (stopping the current turn) — this is different from terminating a session outright, which is what [[Fleet Controls]]' Stop All does.

### Attachments

`send_comm` accepts a JSON array of absolute file paths (up to 10MB each, text/code/config/image/data extensions). Files are copied into the recipient's `attachments/` directory and auto-registered so the recipient can `Read` them without a permission prompt.

### Visibility scope

A minion can only comm minions within its **full hierarchy chain**: all its ancestors, all its descendants, and its direct siblings (other children of the same parent) — computed by walking up and down the parent/child graph (`CommRouter.get_visible_minions`). To reach a minion outside that group, a minion has to ask a common ancestor to relay. The user is not subject to this restriction and can always comm anyone.

### Auto-start on delivery

If the target minion isn't `ACTIVE` when a comm arrives, the router auto-starts it (registering WebSocket/permission callbacks as needed) and waits up to 30 seconds for readiness before delivering — except for `halt`, which only interrupts and never triggers a start.

### `#mentions`

Comm content can include `#MinionName` tags; the router extracts them, but this is currently just tag extraction for display/reference purposes, not a routing mechanism — routing is always driven by `to_minion_name`/`to_minion_id`.

## What's not a distinct feature

There is no separate "Teams" object or grouping construct in the current codebase — the only structure is the parent/child spawn graph described above, plus the ancestor/descendant/sibling visibility rule for comms. If you see the word "team" in a minion's system prompt example, that's just descriptive text a user chose to write, not a modeled entity.

## See also

- [[Core Concepts]] — minions vs. subagents, and other core terminology
- [[Working with Subagents]] — the SDK's in-session Task-tool subagents, distinct from minions
- [[Fleet Controls]] — bulk stop/resume across every minion in a project
- [[Sessions]] — session lifecycle, state, and starting/stopping individual sessions
