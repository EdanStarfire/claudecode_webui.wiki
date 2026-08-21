# MCP Servers

MCP (Model Context Protocol) servers extend what a session's agent can do — giving it tools to talk to Sentry, GitHub, Slack, a database, or any other MCP-compliant service. The WebUI stores MCP server connection details as reusable, named configs in a global **Library**, and sessions attach to them by reference rather than embedding connection details inline.

## What an MCP server config is

Each config (`McpServerConfig` in `src/mcp_config_manager.py`) has an `id`, `name`, and URL-safe `slug` derived from the name, plus a `type` selecting one of three transports:

| Transport | Fields used | Notes |
|---|---|---|
| `stdio` | `command`, `args`, `env` | WebUI launches the server as a local subprocess |
| `sse` | `url`, `headers` | Server-Sent Events transport over HTTP |
| `http` | `url`, `headers` | Streamable HTTP transport |

Common metadata fields:

- `enabled` — disabled configs are skipped when building a session's server list.
- `oauth_enabled` — turns on OAuth 2.1 authorization for `sse`/`http` servers (see below).
- `oauth_client_id` / `oauth_callback_port` — optional pre-registered OAuth app credentials.
- `shared_connection` — opt-in flag to route the server through a single WebUI-managed upstream connection instead of one connection per session (see [Shared connections](#shared-connections)).

Configs are persisted as one JSON file per config under `data/mcp_servers/<slug>.json`. `McpServerConfig.to_sdk_config()` converts a config into the `McpStdioServerConfig` / `McpSSEServerConfig` / `McpHttpServerConfig` shape the Claude Agent SDK expects for `ClaudeAgentOptions.mcp_servers`.

## Managing servers in the Library

**Settings → Library → MCP Servers** lists every global config with its type badge, name, and enabled state, and lets you create, edit, or delete them (`frontend/src/components/configuration/McpConfigTab.vue`). For `stdio` servers the form collects command/args/env; for `sse`/`http` it collects URL and headers plus the OAuth 2.1 section described below.

A few things worth knowing about this screen:

- **Export/Import** — any single config or the whole list can be copied as JSON in the standard `{"serverName": {...}}` `mcpServers` format, and pasted JSON can be imported with a create/update/skip preview before committing (matched by name).
- Changes to a config only take effect for a session on its **next restart** — running sessions keep whatever server set they launched with.
- Deleting a config that's in use doesn't break already-running sessions; they just lose it on their next restart.

## Attaching servers to sessions

A session doesn't own MCP server settings directly — it selects a set of Library configs by ID. `SessionConfig.mcp_server_ids` (`src/session_config.py`) is a `list[str]` of `McpServerConfig.id` values, along with two related toggles: `enable_claudeai_mcp_servers` and `strict_mcp_config` (passes `--strict-mcp-config` to disable the CLI's local `.mcp.json` discovery).

`mcp_server_ids` is one of the fields in the standard 3-tier config resolution chain (`src/config_resolution.py`):

```
session.config > template.config > profile.config > field defaults
```

It belongs to the `mcp` profile area alongside `enable_claudeai_mcp_servers` and `strict_mcp_config`, so a profile or template can supply a baseline server set that a session can override wholesale. There is no field-level merge — whichever layer sets `mcp_server_ids` wins for the entire list, and there is no per-session override of an individual server's command/args/env/url/headers; a session either uses the Library config as-is or doesn't attach it.

At session start, `SessionCoordinator` resolves the effective `mcp_server_ids` and calls `McpConfigManager.get_configs_by_ids()`, which silently skips any ID that's missing or disabled. Each surviving config is attached to the session's MCP server map keyed by its slug, and `mcp__<slug>` is added to the allowed-tools list automatically.

## OAuth 2.1 authorization

`sse`/`http` configs with `oauth_enabled: true` use a full OAuth 2.1 authorization-code flow with PKCE (`src/oauth_manager.py`, `OAuthFlowManager`), built on the `mcp` library's client auth utilities:

1. Protected resource metadata discovery (RFC 9728) and authorization server metadata discovery (RFC 8414).
2. Dynamic Client Registration (RFC 7591) — unless `oauth_client_id` is set on the config, in which case DCR is skipped and that pre-registered client ID is used directly. This is required for servers like Slack's MCP endpoint that don't support DCR.
3. PKCE code verifier/challenge generation and an authorization URL the UI opens in a new tab.
4. Token exchange on callback, storing the resulting access/refresh tokens.

Tokens and client registration info are encrypted at rest with Fernet symmetric encryption (`{data_dir}/oauth_key.bin` as the key, `{data_dir}/oauth_tokens/{server_id}.enc` and `{data_dir}/oauth_clients/{server_id}.enc` for the payloads) — this is separate storage from the Secrets Vault keyring; it exists purely to hold per-MCP-server OAuth session state.

Once connected, `SessionCoordinator._get_mcp_sdk_config()` reads the stored token and adds an `Authorization: Bearer` header when building the server's SDK config for a session. `OAuthRefreshManager` runs one background refresh task per `server_id` (shared across every session using that server), proactively refreshing 300 seconds before the stored expiry and broadcasting an `mcp_oauth_refreshed` event to the UI on success. If a refresh is rejected, stored tokens are cleared and the server shows as needing reconnection.

The MCP Servers screen shows Connect/Disconnect/Reconnect controls and an auth-status badge per server. There's also an "Import as Proxy Secret" action that copies the current OAuth tokens into the Secrets Vault as an `oauth2`-type secret and rewrites the config's `Authorization` header to a `${secret:<name>}` placeholder — see below and [[Secrets Vault]] — which hands ongoing token refresh over to the vault's own refresh manager and enables the proxy-injection path for Docker-isolated sessions.

## `${secret:NAME}` placeholders

Instead of pasting a live token into a header, env var, URL, command, or argument, an MCP config can reference a Secrets Vault entry by name using a placeholder:

```
${secret:my-github-token}
```

The matching regex is exact and simple (`src/mcp/secret_resolver.py`):

```python
_SECRET_REF_RE = re.compile(r"\$\{secret:([^}]+)\}")
```

`find_secret_ref_names()` scans a string for references, and `resolve_secret_refs_in_str` / `resolve_secret_refs_in_mapping` / `resolve_secret_refs_in_list` replace every match with the plaintext value read from the vault, batching all names in one vault call per string. This resolution happens **at connect time**, not at config-save time — the placeholder is what's actually persisted in the config JSON.

Which resolution path is used depends on `shared_connection`:

- **Shared-connection servers** resolve placeholders in-process via `SharedMcpConnectionManager`, since that path has no Docker proxy sidecar in front of it.
- **Per-session (non-shared) `sse`/`http` servers** rely on the Docker proxy sidecar to substitute the placeholder into outbound requests. Because of that, the WebUI **fails closed**: if a selected config's headers contain a `${secret:...}` reference and `docker_proxy_enabled` isn't turned on for that session, session start raises an error rather than sending a literal placeholder string upstream.

A form-level tip in the MCP Servers UI notes that the *generic* secret type does literal placeholder substitution, while other secret types (e.g. `bearer`, `oauth2`) replace the entire header value with a formatted string (`Bearer <token>`, etc.) — see the type table in [[Secrets Vault]] for how each type's `inject()` behaves.

## Shared connections

Setting `shared_connection: true` on an `sse`/`http` config routes it through `SharedMcpConnectionManager` (`src/mcp/shared_connection_manager.py`): the WebUI process opens and holds one upstream `ClientSession` per config, shared by every session that attaches it, rather than each session opening its own connection. The connection is opened lazily on first attach, kept alive for the process lifetime, and refcounted — it's torn down once every attaching session releases it or the config is deleted. On OAuth token refresh, the shared connection is transparently torn down and reopened with the new token. This is useful for MCP servers with limited concurrent-connection budgets, or ones with per-connection rate limits.

## See also

- [[Secrets Vault]] — where `${secret:NAME}` values actually live, and how `assigned_secrets` differs from this placeholder mechanism.
- [[Sessions]] — how a session's effective config (including `mcp_server_ids`) gets resolved and applied at start.
- [[Templates]] and [[Profiles]] — the other two tiers of the config resolution chain that can supply a default MCP server set.
- [[Docker Isolation & Sandboxing]] — the proxy sidecar that performs placeholder substitution for non-shared servers.
