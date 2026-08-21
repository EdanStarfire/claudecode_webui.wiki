# FAQ & Troubleshooting

Grounded troubleshooting entries for real, documented behavior in the app - not generic advice.

## The server refuses to start with `--host 0.0.0.0` (or any non-localhost address)

**Cause:** Network binding is gated deliberately in `main.py`/`src/config_manager.py`, independent of authentication. Binding to anything other than `127.0.0.1`/`localhost`/`::1` requires both `allow_network_binding` and `acknowledged_risk` to be `true` in the app config file; otherwise startup is refused outright (the process exits - it does not silently fall back to localhost).

**Fix:** Edit `~/.config/cc_webui/config.json`:

```json
{
  "networking": {
    "allow_network_binding": true,
    "acknowledged_risk": true
  }
}
```

Then restart the server. Full detail (including why it's gated this way and how the accompanying auth token works) is in [[Network Access & Security]].

## Secrets stop working / can't be read after restart on a headless Linux box

**Cause:** On startup, `configure_keyring()` (`src/secrets_keyring.py`) probes the native OS keyring (SecretService, Keychain, Credential Manager). On a headless Linux server there usually isn't one, so it falls back to `CryptFileKeyring`, an encrypted file at `~/.config/cc_webui/keyring.enc`. That fallback needs an unlock key from the `CC_WEBUI_KEYRING_PASSWORD` environment variable. If it isn't set, the app logs a warning and keeps running, but the encrypted file has no usable key - secrets stored under it will not be readable until the variable is set.

**Fix:** Set `CC_WEBUI_KEYRING_PASSWORD` to a strong, stable value in the environment the server runs under, then restart. Keep it stable across restarts (changing it makes previously-stored secrets unreadable, since it's the decryption key for the file). The active backend and whether the password is set are both surfaced via `/api/system/secrets-backend-status`, which is what backs the corresponding indicator in Settings.

## A Docker-isolated session with an MCP server fails to start: "MCP header secret references (`${secret:...}`) require `docker_proxy_enabled=True`"

**Cause:** This is a deliberate fail-closed check in `SessionCoordinator` (`src/session_coordinator.py`). If a session's MCP server config is a non-shared SSE/HTTP server whose headers contain a `${secret:NAME}` placeholder, that placeholder has to be resolved somewhere. For host-side ("shared connection") MCP configs, `src/mcp/secret_resolver.py` resolves it in-process before the connection opens - those are exempt. But for a Docker-isolated session's own (non-shared) MCP servers, resolution has to happen in the mitmproxy sidecar so the plaintext secret never enters the container. If `docker_proxy_enabled` isn't turned on for that session, there is no sidecar to do that substitution - so rather than send the literal, unresolved `${secret:NAME}` string upstream (which would either leak the placeholder or just fail authentication silently), the WebUI refuses to start the session at all.

**Fix:** Either enable the Docker proxy sidecar for that session/template/profile (`docker_proxy_enabled: true`), or remove the `${secret:...}` reference from that MCP server's headers if it doesn't actually need injected credentials in that context.

## The app exposes `/docs` - is that safe to leave up?

`/docs` (Swagger UI) and `/redoc` are FastAPI's default interactive API docs and are not disabled in this app. They're subject to the same `AuthMiddleware` token check as the rest of `/api/...` when authentication is enabled, so on a properly gated non-localhost deployment they aren't any more exposed than the rest of the API. On a bare localhost run (auth off by default) they're reachable to anything on the same machine, same as every other route - see [[Network Access & Security]] for what "auth off" actually means in that mode.

## See also

- [[Network Access & Security]]
- [[Secrets Vault]]
- [[MCP Servers]]
