# Permissions

Every tool call an agent makes - editing a file, running a shell command, calling an MCP tool - passes through a permission decision before it executes. This page covers the permission modes a session can run in, the tool allow/deny rules that scope what's even reachable, and the floating permission queue UI where a user reviews requests that need a live decision.

## Permission modes

`PermissionMode` (`src/models/permission_mode.py`) defines the valid values for `SessionConfig.permission_mode` (`src/session_config.py`, default `"acceptEdits"`), passed straight through to the SDK's `ClaudeAgentOptions(permission_mode=...)`:

| Value | UI label | Behavior |
|---|---|---|
| `default` (alias `manual`) | Manual | Every tool call is prompted for individually. |
| `acceptEdits` | Accept Edits | File edits are auto-accepted; other tool categories still prompt. |
| `plan` | Plan | The agent plans without executing side-effecting tools. |
| `dontAsk` | Don't Ask | Skips prompting for a broader set of routine operations than `acceptEdits`. |
| `auto` | Auto | Automatic handling of permission decisions beyond `dontAsk`. |
| `bypassPermissions` | Bypass | No prompting at all - every tool call is allowed. |

These are set from **Settings → permissions** (a `button-group` widget, `frontend/src/components/configuration/fields/fieldSchemas.js`) and resolve through the same 3-tier chain as everything else: `session.config > template.config > profile.config`, scoped to the `permissions` [[Profiles|profile area]] alongside `allowed_tools`, `disallowed_tools`, `additional_directories`, and `setting_sources` (`src/config_resolution.py`). A session's mode can also change mid-conversation - `SessionCoordinator.set_permission_mode()` calls the SDK's own `set_permission_mode()` on the live connection, and the CLI can request a mode change itself (surfaced as a `permission_mode_change` system message in the transcript).

## Tool allow/deny rules

Independent of the mode, `SessionConfig.allowed_tools` and `disallowed_tools` (both `list[str] | None`) restrict which tools the agent can even attempt to call - edited via tag-input widgets in the same `permissions` settings section, with quick-add lists for common tools/deny patterns. These are passed to the SDK as `allowed_tools`/`disallowed_tools` in `ClaudeAgentOptions` (`src/claude_sdk.py`), so a tool that isn't allowed (or is explicitly disallowed) never reaches the permission-mode decision at all - it's filtered out before the mode even gets a say. A rule can be a bare tool name (`Read`) or scoped to a specific pattern (`Bash(gh issue view:*)`), the same format the permission-queue "apply suggestions" flow writes back into `allowed_tools` when a user approves a suggested rule.

Before falling through to the mode/tool-list decision, an internal handler (`InternalPermissionHandler`, `src/hooks/pretooluse_handler.py`) auto-approves or auto-denies certain requests without ever prompting:

- Operations the CLI infers are scoped to internally-managed directories (session history, plan files) are auto-approved against those specific paths.
- Certain Legion-only tool calls are auto-denied with a redirect message - e.g. `SendMessage` and background `Agent` runs aren't available in Legion sessions; the agent is told to use `mcp__legion__send_comm` / `mcp__legion__spawn_minion` instead (see [[Minion Hierarchies & Communication]]).
- A fixed set of dangerous `Bash` command patterns (`rm`, `chmod`, `chown`, `mv`, `dd`, redirect-overwrite, etc.) is never allowed to auto-approve via an inferred suggestion, even if the CLI's own suggestion would otherwise match an internal allow rule - these always fall through to a real user prompt.

## The floating permission queue

When a tool call needs an actual user decision, it's tracked by `PermissionService` (`src/permission_service.py`), which pauses the session, stores the request, and waits on an `asyncio.Future` for the frontend's response over the websocket - indefinitely, with no timeout. On the frontend, every open request across the session surfaces in `PermissionQueue.vue` (`frontend/src/components/messages/`), a floating overlay separate from the main transcript:

- **Desktop**: a corner card stack anchored to the bottom-right of the session view, one `PermissionQueueCard.vue` per pending request, with a count badge and a minimize toggle.
- **Mobile**: a floating action button showing the pending count, which opens a bottom sheet with the same card list.

Each card shows which agent is asking (color-coded dot + label - useful when multiple minions in a hierarchy have requests open at once), which tool it wants to use, and **Approve** / **Deny** buttons that resolve the request via the same `handlePermissionResponse` + `sendPermissionResponse` calls the inline transcript prompt (`PermissionPrompt.vue`) uses - there's no separate code path for queue-driven decisions. A **View in context** link scrolls the transcript to the exact tool call the request belongs to (including scrolling into a collapsed subagent leg if the request originated from one), for when a bare tool name/args summary isn't enough to decide.

Because a session can be `PAUSED` while blocked on a permission decision (see [[Sessions]] session states), and because #1746 changed the pause to track *per-request* open sets rather than a single session-wide flag, resolving one agent's request in a hierarchy no longer clears another still-open agent's paused state on the same session - each pending request is tracked independently until every one of them resolves.

## AskUserQuestion: a special case in the queue

`AskUserQuestion` is a tool call, so it goes through the exact same permission-request plumbing as any other tool - but a plain Approve/Deny doesn't make sense for it, since the agent is actually asking a question with options (and possibly free-text) rather than requesting a side-effecting action. `PermissionQueueCard.vue` detects this (`toolCall.name === 'AskUserQuestion'`, the same check `PermissionPrompt.vue` and `TimelineDetail.vue` use) and swaps its buttons for a single **"Go to context to review questions"** directive plus a **View in context** link - answering happens inline in the transcript, not from the floating queue.

In context, `PermissionPrompt.vue` renders `AskUserQuestionToolHandler.vue` (`frontend/src/components/tools/`) instead of the standard allow/deny UI: each question shows its options as radio buttons (single-select) or checkboxes (multi-select), plus an "Other" free-text option, with a **Submit Answers** button (enabled once every question has a valid selection) and a **Skip** button that denies the request. Submitted answers travel back as `updated_input` on the permission response (`response.get("updated_input")` in `permission_service.py`), which is how the agent receives the actual answer text rather than a bare allow/deny. If a session is interrupted mid-question, the handler falls back to an **orphaned** read-only view showing whatever answer (if any) had already been staged before the interrupt, so the transcript still makes sense afterward.

## Where permissions fit among the 6 Profile areas

`permissions` is one of the six fixed `PROFILE_AREAS` (see [[Profiles]]), covering `permission_mode`, `allowed_tools`, `disallowed_tools`, `additional_directories`, and `setting_sources`. Like every other area, it resolves through **Profile → Template → Session**: a permissions profile can define a baseline mode/tool-list (e.g. a locked-down "read-only" profile), a template can reference it via `profile_refs` and override specific fields, and a session can override further on top of that. This is the mechanism the [[Docker Isolation & Sandboxing|Safe Sandbox]] template actually relies on for its restrictions - its `permission_mode`/`allowed_tools` values are plain `permissions`-area config, resolved the same way as any other template's.

## Minion-to-minion boundary (cross-link)

When one minion spawns another via `spawn_minion`, the spawning minion picks *which* template to use but cannot set permissions, tool access, or Docker isolation directly on the child - those come entirely from the chosen template (and the profiles it references). This is documented in full on [[Templates]]; the short version is that `spawn_minion` can't be used to grant a child minion permissions beyond what some existing template already allows.

## See also

- [[Sessions]] - `permission_mode` as a session config field and the `PAUSED` state a pending permission puts a session into
- [[Templates]] and [[Profiles]] - the `permissions` profile area and the Profile → Template → Session resolution chain
- [[Docker Isolation & Sandboxing]] - the "Safe Sandbox" template's actual safety mechanism, and how permissions relate to container/OS isolation
- [[Minion Hierarchies & Communication]] - the Legion tool-block rules (`SendMessage`, background `Agent`) enforced ahead of the normal permission flow
- [[Secrets Vault]] - a separate authorization layer (target hosts) for what a secret can be injected into, independent of tool permissions
