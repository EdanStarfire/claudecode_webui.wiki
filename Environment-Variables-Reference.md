# Environment Variables Reference

Claude WebUI itself reads very few environment variables directly - most runtime configuration is either a CLI flag (see [[Installation]]) or a setting in `~/.config/cc_webui/config.json` (see [[Settings Reference]]). This page lists every environment variable the *server process* actually reads, plus a couple of build/dev-time variables you'll encounter working on the frontend.

It does not cover environment variables the app **sets** for spawned child processes (Claude Code CLI subprocesses, Docker containers) - those are outbound, derived from session/template/profile config or from the `background_calls` settings, and are documented alongside that config on [[Settings Reference]] and [[Docker Isolation & Sandboxing]] instead.

## Secrets & auth

| Variable | Purpose | Required? | Default |
|---|---|---|---|
| `CC_WEBUI_KEYRING_PASSWORD` | Unlocks the `CryptFileKeyring` fallback backend (`~/.config/cc_webui/keyring.enc`) when the native OS keyring is unavailable, e.g. on a headless Linux server. Read by `configure_keyring()` in `src/secrets_keyring.py` at startup. | Conditionally - only needed if the native keyring backend isn't usable. Without it, the fallback still activates but secrets aren't readable until it's set and the server is restarted. | None |

Full detail on the keyring backend selection and fallback behavior is on [[Secrets Vault]] - not repeated here.

## Server / networking

| Variable | Purpose | Required? | Default |
|---|---|---|---|
| `WEBUI_BASE_URL` | The internal URL the Docker proxy sidecar's `mitmproxy` addon (`src/docker/proxy/addon.py`) calls back to (e.g. to resolve secrets via `/api/sessions/{id}/secrets/resolve`). `main.py` sets this itself at startup via `os.environ.setdefault("WEBUI_BASE_URL", f"http://cc-webui.internal:{args.port}")`, so it self-configures to match whatever `--port` you started the server with - you normally never need to set it by hand. `src/session_coordinator.py` reads it back out when threading the value into a session's proxy sidecar. | No - auto-set by the app | `http://cc-webui.internal:8000` (the addon's own fallback if the variable is entirely absent) |

See [[Network Access & Security]] for `--host`/`--port`/auth-token behavior, and [[Docker Isolation & Sandboxing]] for what the proxy sidecar does with this URL.

## Frontend dev server (Vite) - development only

These are read by `frontend/vite.config.js` at dev-server startup, not by the production server or the built frontend bundle. They're set via `frontend/.env` (see `frontend/.env.example`) and only matter if you're running `npm run dev`.

| Variable | Purpose | Required? | Default |
|---|---|---|---|
| `VITE_BACKEND_HOST` | Host the Vite dev server proxies `/api`, `/ws`, and `/oauth` requests to. | No | `0.0.0.0` (per `.env.example`; `vite.config.js` itself falls back to `localhost` if unset) |
| `VITE_BACKEND_PORT` | Port the Vite dev server proxies requests to - set this to match whatever `--port` you started the backend on (e.g. `8000` for a normal instance, `8001` for a test/mock-SDK instance). | No | `8001` |

## Environment variables the app is aware of but doesn't itself read

`CLAUDECODE` is set by the Claude Code CLI itself (not by this app) to detect nested-session launches; WebUI only references it in an error message (`src/claude_sdk.py`) explaining that you'd need to unset it before running an inner Claude Code session outside a container. It isn't something you configure for the WebUI server.

## See also

- [[Settings Reference]] - app-level settings that live in `config.json` rather than the environment.
- [[Secrets Vault]] - `CC_WEBUI_KEYRING_PASSWORD` and the keyring backend in full.
- [[Network Access & Security]] - `--host`/`--port`/auth-token CLI flags and the network-binding gate.
- [[Docker Isolation & Sandboxing]] - the proxy sidecar `WEBUI_BASE_URL` talks to, and the env vars set on spawned session containers.
- [[Installation]] - CLI flags (`--host`, `--port`, `--data-dir`, `--token`, etc.) that are configuration but not environment variables.
