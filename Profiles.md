# Profiles

A **profile** is a small, reusable, named slice of configuration scoped to exactly one settings area — a way to define something like "the permission rules I always want for sandboxed work" or "the model I always want for cheap background tasks" once, and apply it across many templates or sessions instead of repeating the same fields everywhere.

## What a profile is

A `ConfigProfile` (`src/config_profile.py`) has:

| Field | Purpose |
|---|---|
| `name` / `slug` | Display name and lookup key |
| `area` | Which of the 6 fixed `PROFILE_AREAS` this profile's fields belong to (see below) — a profile can only contain fields from its own area |
| `description` | Shown in profile pickers |
| `config` | A dict of field values, restricted to the fields valid for `area` |

Profiles are intentionally narrow: a single profile can't mix, say, model settings and permission settings — that separation is what lets a template combine, for example, one "aggressive-model" profile with a completely independent "locked-down-permissions" profile, rather than forcing every reusable config bundle to be all-or-nothing.

## The 6 profile areas

`PROFILE_AREAS` fixes profiles to one of:

| Area | Example fields |
|---|---|
| `model` | Model selection, provider/tier fields (see [[Providers]]) |
| `permissions` | Permission mode, tool allow/deny rules |
| `system_prompt` | System prompt text or reference |
| `mcp` | `mcp_server_ids`, `enable_claudeai_mcp_servers`, `strict_mcp_config` (see [[MCP Servers]]) |
| `isolation` | Docker isolation settings, network access rules |
| `features` | Behavioral flags — timestamp injection, resume-batch delay, subagent spawn limits, extra environment variables, and similar cross-cutting toggles |

A **past migration** worth knowing about if you're reading old data or docs: `extra_env` and `max_subagent_spawn_depth` originally lived under the `isolation` area, but were reclassified into `features` — they're not fundamentally about sandboxing/Docker, and grouping them under `features` matches how they're actually used. If you see older references to these fields under `isolation`, that's out of date.

## Managing profiles in Settings → Library → Profiles

The Profiles library section groups existing profiles by area and lets you create, edit, duplicate, or delete them. Creating a profile starts by picking its area, which determines which config widgets are shown — the same widgets used elsewhere for that area's fields (e.g. picking an area of `mcp` shows the same MCP server picker used on a session's own config).

Import/export uses the same JSON-envelope-with-preview pattern as [[Templates]] and MCP server configs — profiles can be shared or version-controlled outside the app, with a create/update/skip preview (matched by name) before committing an import.

## Resolution: Profile → Template → Session

Profiles sit at the base of the standard 3-tier config resolution chain:

```
profile.config → template.config → session.config
```

A [[Templates|template]]'s `profile_refs` list names profiles to pull in, per area, before the template's own `config` fields override them; anything set directly on a session then has the final say over both. Because a profile is scoped to a single area, a template can reference multiple profiles at once (one per area it cares about) without them stepping on each other's fields.

## See also

- [[Templates]] — the layer that references profiles via `profile_refs`, and adds template-specific fields on top
- [[Sessions]] — the layer that has final say in the resolution chain
- [[MCP Servers]] and [[Providers]] — where the fields behind the `mcp` and `model` areas actually live and behave
- [[Core Concepts]] — the Profile → Template → Session vocabulary
