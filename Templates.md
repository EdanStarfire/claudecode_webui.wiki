# Templates

A **template** is a reusable configuration bundle applied when a minion is created — a named starting point (role, system prompt, model, permissions, MCP servers, watchdog behavior, and more) so you don't have to hand-configure every new session from scratch. Templates are stored centrally in the Library and referenced by name, both from the UI's "New Session" flow and from `spawn_minion` calls made by other minions.

## What a template is

A `MinionTemplate` (`src/minion_template.py`) is stored as a pair of files under `data/templates/`:

- `<slug>.json` — structured fields (name, description, config values, watchdog settings, capabilities)
- `<slug>.md` — the system prompt, kept as its own Markdown file rather than a JSON string field, so it's easy to read and edit directly

| Field | Purpose |
|---|---|
| `name` / `slug` | Display name and the URL-safe/lookup key used by `template_name` references |
| `description` | Shown in template pickers; purely descriptive |
| `role` | Short label describing the template's intended purpose (e.g. "Issue Builder") |
| `config` | A full `SessionConfig`-shaped dict — model, permission mode, Docker isolation, MCP server IDs, provider fields, etc. — see [[Sessions]] for the field set |
| `profile_refs` | Profile names to pull config from, by [[Profiles|profile area]], before the template's own `config` overrides apply |
| `system_prompt` | Loaded from the paired `.md` file, not stored inline in the JSON |
| `watchdog` | Idle/stall detection settings — see below |
| `capabilities` | Free-text tags describing what the template is good for, surfaced in template pickers and to minions choosing a template for `spawn_minion` |

### Watchdog settings

Templates can configure a **watchdog** — automatic detection of a minion that's gone idle or stalled mid-task, with a configurable action (nudge it with a comm, or halt it) after a timeout. This is template-level configuration rather than a global setting because different roles have very different "normal" idle patterns — a long-running researcher minion and a fast-turnaround Q&A minion warrant different thresholds.

## Built-in templates

Seven templates ship by default and are recreated automatically if missing:

| Template | Role |
|---|---|
| Agent | General-purpose, minimal constraints — the default starting point |
| Code Expert | Deep-dive code analysis and implementation work |
| Issue Builder | Implements an approved plan for a GitHub issue in a worktree |
| Issue Planner | Investigates and plans a GitHub issue before implementation |
| Project Manager | Coordinates other minions; typically an overseer role |
| Safe Sandbox | Tightly constrained permissions/tools for lower-trust work |
| Web Researcher | Configured with web search/fetch access for research tasks |

## Managing templates in Settings → Library → Templates

The Templates library section lists every template with its role/description, and lets you create, edit, duplicate, or delete them. Editing a template's `config` reuses the same config-editing widgets as a session's own settings panel (model, permissions, MCP servers, provider selection, etc. — see [[Sessions]], [[MCP Servers]], [[Providers]]), plus dedicated fields for the system prompt, watchdog thresholds, and capability tags.

**Import/export** uses a JSON envelope so templates can be shared or checked into version control outside the app:

```json
{
  "name": "My Custom Template",
  "role": "...",
  "config": { ... },
  "system_prompt": "...",
  "watchdog": { ... }
}
```

Importing shows a create/update/skip preview (matched by name) before committing, the same pattern used by MCP server and Profile import.

## Using a template

- **From the UI**, the "New Session" flow lets you pick a template, which pre-fills every config field; anything you change afterward is a per-session override on top of the template's values.
- **From another minion**, `spawn_minion`'s `template_name` parameter selects a template by name. This is also a **security boundary**: a spawning minion can choose *which* template to use, but cannot directly set permissions, tool access, Docker isolation, or other sensitive config on the child it creates — those all come from whatever the chosen template (and the profiles it references) already specify. A minion can't use `spawn_minion` to grant a child capabilities beyond what some existing template already allows.

## Resolution: Profile → Template → Session

Templates sit in the middle of the standard 3-tier config resolution chain:

```
profile.config → template.config → session.config
```

A template's `profile_refs` pull in profile values first (scoped to each profile's [[Profiles|area]]), the template's own `config` fields override those, and then anything set directly on the session (at creation time or later) has the final word. See [[Profiles]] for how profile areas work and [[Sessions]] for the full session config field set.

## Skills

**Skills** are a related but distinct concept: reusable, parameterized workflow instructions (Markdown files with a `SKILL.md` convention) that a session's agent can invoke by name — not a config field on a template, but files synced into a session's own filesystem.

Twelve default skills ship with the app, covering common workflows across development, planning, and documentation tasks; `SkillManager.sync()` keeps a session's local skill directory (`~/.claude/skills/` inside the session's working environment, or its container for Docker-isolated sessions) up to date with the current default set via symlinks, so updates to the built-in skills propagate without per-session copying.

Sessions can also create their **own** custom skills at runtime, gated by the `skill_creating_enabled` config flag — when enabled, the agent can write a new `<working-directory>/.claude/skills/<name>/SKILL.md` file that becomes available immediately (skills are hot-reloaded, no restart required). This is how a minion can build up its own reusable playbooks over the course of a long-running task, rather than being limited to the fixed default set.

## See also

- [[Profiles]] — the layer templates pull baseline config from, scoped by area
- [[Sessions]] — the full session config field set a template pre-fills
- [[MCP Servers]] and [[Providers]] — Library objects a template's `config` can reference
- [[Core Concepts]] — the minion/session vocabulary and the Profile → Template → Session chain
