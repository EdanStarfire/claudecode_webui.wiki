# Secrets Vault

The Secrets Vault is host-level, typed credential storage for anything a session, template, profile, or MCP server config needs to authenticate with — API keys, bearer tokens, basic-auth passwords, OAuth2 access tokens, SSH keys, or arbitrary values. Secret **values** never touch the WebUI's own JSON metadata store; they live in the OS keyring (or an encrypted-file fallback) under a name you choose, and only that name is ever referenced elsewhere.

## Storage backend

`src/secrets_keyring.py` wraps the `keyring` Python library under a fixed service name, `cc_webui`, using each secret's name as the keyring username. On startup `configure_keyring()` probes the native OS keyring backend (SecretService on Linux, Keychain on macOS, Credential Manager on Windows) with a round-trip write/read/delete; if that's unavailable — most commonly on a headless Linux server — it falls back to `CryptFileKeyring`, an encrypted file at `~/.config/cc_webui/keyring.enc`, unlocked with the `CC_WEBUI_KEYRING_PASSWORD` environment variable. If that variable isn't set, the fallback still activates but secrets won't be readable until it's configured and the server restarts; the active backend name and any warning are surfaced in the Settings UI so this isn't a silent failure.

Metadata about a secret — its name, type, target hosts, injection config, refresh config, etc. — is a `SecretRecord` (`src/models/secret_record.py`) stored separately (as JSON, not in the keyring). The record's `to_dict()` never includes a value field; the plaintext only ever comes from a keyring read.

## Typed secrets

Every secret has a `type`, and the type determines both what extra metadata fields are valid and how the value gets injected into outbound requests when a session is Docker-isolated behind the proxy sidecar. Handlers live in `src/secret_types/` (one file per type, all implementing `SecretTypeHandler.inject()`/`.scrub()`):

| Type | Extra fields | Injection behavior |
|---|---|---|
| `api_key` | `injection.location` (`header` or `query_param`), `injection.header_name`, `injection.prefix`, `injection.param_name` | Header: replaces placeholder with `{prefix} {value}` (or bare value if no prefix). Query param: substitutes into a named query parameter. |
| `basic_auth` | `username` (plaintext metadata; password is the keyring value) | Replaces placeholder with `Authorization: Basic base64(username:password)`. |
| `bearer` | — | Replaces the entire header value containing the placeholder with `Bearer <token>`. |
| `generic` | — | Literal substring substitution of the placeholder anywhere it appears — headers, query params, or request body. |
| `oauth2` | `refresh` (`RefreshSpec`: `token_url`, `client_id`, `refresh_token_secret_name`, `client_secret_secret_name`, `expires_at`, `buffer_seconds`), `scrub` (required) | Injects `Authorization: Bearer <access_token>`; supports proactive refresh (see below) and response-body capture via `scrub`. |
| `ssh_key` (formerly `ssh`) | `public_key_openssh`, `fingerprint_sha256`, `key_type` (all derived, never user-supplied) | Not injected via the HTTP proxy at all — delivered to agent containers as a tmpfs-mounted file. `validate()` parses the PEM with the `cryptography` library to derive the public key/fingerprint; `materialize()` writes it to disk with `0o600` permissions. |

All types share two optional injection mechanisms independent of the proxy path: `inject_env` (an environment variable name the value is exported as) and `inject_file` (a `path`, `format` — `yaml`/`json`/`toml`/`raw` —, `permissions`, and optional dot-separated `key_path` describing where in a structured file the value should be placed). Every type except `ssh_key` also has `target_hosts` — the hostnames/wildcard patterns the value is allowed to be injected into.

## Creating and managing secrets

**Settings → Library → Secrets** (`frontend/src/components/settings/sections/LibrarySecretsSection.vue`) groups secrets by type with a quick-create button per category, and shows per-row chips for target hosts (or SSH fingerprint), an OAuth2 expiry countdown where relevant, and a usage count. Selecting a row opens `SecretGeneralSection.vue`, a single form that adapts its fields to the chosen type — name and type are fixed at creation time; the value field is always write-only, showing a blank input that means "leave the current value unchanged" on edit rather than ever displaying it back.

The API surface (`src/routers/secrets.py`) is a standard CRUD set — `GET/POST /api/secrets`, `PATCH /api/secrets/{name}`, `DELETE /api/secrets/{name}` — plus `POST /api/secrets/{name}/refresh` to manually trigger an OAuth2 token refresh. There's also a per-session `GET /api/sessions/{id}/secrets/resolve` endpoint authenticated with a session-scoped Bearer token (not the global operator token), which is how the Docker proxy sidecar fetches its assigned secrets without ever holding the operator's own credentials.

## Referencing a secret: two different mechanisms

There are two distinct, unrelated ways something can point at a vault secret — don't conflate them:

1. **`assigned_secrets`** — a `list[str]` of secret names on `SessionConfig` (`src/session_config.py`), also present on templates and profiles as part of the same 3-tier resolution chain used everywhere else (`session.config > template.config > profile.config`). This is direct injection: secrets named here get delivered into the session's environment/filesystem (via `inject_env`/`inject_file`) or proxy-injected into outbound HTTP requests when the Docker proxy sidecar is enabled, scoped to each secret's own `target_hosts`.

2. **`${secret:NAME}` placeholders** — used specifically inside MCP server config fields (env values, headers, URL, command, args), resolved at *connect time* rather than being a config-time assignment. This is covered in detail on [[MCP Servers]]. A secret referenced this way doesn't need to also appear in a session's `assigned_secrets` list — it's a separate lookup path.

`src/secret_usage.py` computes per-secret usage counts across both mechanisms (see below), which is the clearest place to see how they're treated as related-but-distinct.

## OAuth2 secrets and refresh

An `oauth2`-type secret's `value` in the keyring is the current access token. Because access tokens expire, the record carries a `refresh` block (`RefreshSpec`) pointing at the sibling secrets needed to get a new one:

- `refresh_token_secret_name` — **required**; the name of another secret record holding the refresh token value.
- `client_secret_secret_name` — optional; a sibling secret holding a confidential client secret, sent as `client_secret` in the refresh POST if present.
- `token_url`, `client_id`, `buffer_seconds` (default 60s — how long before expiry to refresh), `expires_at`.
- `last_refresh_at` / `last_refresh_status` / `last_refresh_error` — refresh lifecycle tracking, updated after each attempt.

`OAuth2Handler.refresh()` (`src/secret_types/oauth2.py`) POSTs a standard `grant_type=refresh_token` request to `token_url` using the referenced refresh token (and client secret, if configured), and returns the new access token plus updated `refresh` metadata for the caller to persist back to the keyring. `SecretRecord.validate()` enforces that `scrub` is required whenever `type == oauth2` — it's how a token rotated by the *upstream* server mid-response (rather than by the vault's own proactive refresh) gets captured and written back.

Proactive refresh is driven by `VaultRefreshManager` (`src/vault_refresh_manager.py`), which schedules one background `asyncio` task per `oauth2` secret that has a `refresh` block. On startup it schedules a task for every existing OAuth2 secret; on create/update of an oauth2 secret with `refresh` set, the API layer calls `schedule_secret()` to (re)schedule it. This mirrors `OAuthRefreshManager` used for MCP server OAuth 2.1 connections ([[MCP Servers]]), but the two are separate systems — vault OAuth2 secrets are user-managed credentials refreshed independently of any specific MCP server's own OAuth flow, though the "Import as Proxy Secret" action on an MCP server can create one from an already-authenticated MCP OAuth connection.

## Usage counts

`src/secret_usage.py` computes, per secret name, how many sessions, templates, profiles, and MCP server configs reference it, plus which OAuth2 secrets depend on it as a refresh-token or client-secret sibling:

```python
{
  "sessions": 0, "templates": 0, "profiles": 0,
  "mcp_servers": 0, "oauth2_dependents": [], "total": 0,
}
```

`assigned_secrets` lists are counted directly (with a defensive coercion for cases where the field was stored as a comma-separated string rather than a list). MCP server usage is counted by scanning every config's `env`, `headers`, `url`, `command`, and `args` for `${secret:NAME}` references via the same `find_secret_ref_names()` used by the MCP resolution path. A secret that's the `refresh_token_secret_name` or `client_secret_secret_name` of some OAuth2 secret is counted as in-use through that dependency, even if nothing else references it directly — so deleting what looks like an "unused" refresh-token secret can silently break a dependent OAuth2 secret's ability to refresh. The Secrets Library UI surfaces this as an "N in use" chip per secret, with a tooltip breaking the count down by category.

## See also

- [[MCP Servers]] — the `${secret:NAME}` placeholder mechanism and OAuth 2.1 for MCP connections.
- [[Sessions]] — how `assigned_secrets` fits into session config resolution.
- [[Templates]] and [[Profiles]] — the other layers that can assign secrets to a session.
- [[Docker Isolation & Sandboxing]] — the proxy sidecar that performs proxy-side secret injection for isolated sessions.
