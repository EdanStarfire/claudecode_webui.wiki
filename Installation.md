# Installation

Claude WebUI runs as a single Python process (FastAPI + uvicorn) that serves both the API and the built frontend. There's no separate frontend server to run in normal use — the Vue app is built to static assets and served by the same process.

## Prerequisites

- **Python 3.13+**
- **[uv](https://docs.astral.sh/uv/)** — used for dependency management and running the app. Install it per the [uv docs](https://docs.astral.sh/uv/getting-started/installation/) if you don't already have it.
- **Claude Code installed and authenticated** — the app drives the Claude Agent SDK, which relies on your existing Claude Code credentials.

## Install

```bash
git clone https://github.com/EdanStarfire/claudecode_webui.git
cd claudecode_webui
uv sync
```

`uv sync` reads `pyproject.toml`/`uv.lock` and creates a local virtual environment with all dependencies pinned (FastAPI, uvicorn, the `claude-agent-sdk`, `croniter`, `keyring`, `litellm[proxy]`, and so on).

## Run it

```bash
uv run python main.py
```

By default this:

- Binds to `127.0.0.1` (localhost only) — nothing on your LAN or the internet can reach it.
- Listens on port **8000**.
- Uses `./data` (relative to your working directory) as the data directory, creating it if it doesn't exist.

Open `http://localhost:8000` in a browser.

## Common flags

| Flag | Default | Purpose |
|---|---|---|
| `--host` | `127.0.0.1` | Bind address. Set to `0.0.0.0` (or another interface) to allow remote access — see [[Network Access & Security]] before doing this. |
| `--port` | `8000` | Port to bind to. |
| `--data-dir` | `./data` | Where sessions, projects, config, logs, and other state are stored. Point this somewhere persistent (e.g. outside a container's ephemeral filesystem) if you're running long-lived deployments. |
| `--experimental` | off | Enables experimental features (Agent Teams). |

Run `python main.py --help` for the full list, including mock-SDK testing flags and a long block of `--debug-*` flags (`--debug-sdk`, `--debug-legion`, `--debug-permissions`, `--debug-storage`, `--debug-queue-manager`, `--debug-all`, and more) used for troubleshooting specific subsystems. You generally won't need these day to day — reach for them (and the corresponding section of `--help`) when diagnosing a specific problem, not as a matter of routine.

## Authentication token

On startup, unless you're bound to localhost, the app requires authentication. It will either:

- Generate a random token automatically (`secrets.token_urlsafe(32)`) and print it to the console along with a ready-to-use URL, e.g.:

  ```
  ============================================================
    AUTHENTICATION ENABLED
    Token: <random-token>

    Open in browser with token:
    http://<host>:<port>/?token=<random-token>
  ============================================================
  ```

- Or use a token you supply yourself with `--token=<your-token>`, which is useful if you want a stable URL across restarts (e.g. for bookmarking or scripting).

When bound to `127.0.0.1`/`localhost`/`::1`, authentication is off by default (there's nothing to protect against on a purely local bind), but you can force it on with `--force-auth`, or explicitly disable it even on a non-localhost bind with `--no-auth` (not recommended — see [[Network Access & Security]]).

## Exposing it beyond localhost

Binding to anything other than localhost (`--host 0.0.0.0`, a specific LAN IP, etc.) is blocked by a separate, deliberate config gate before the server will even start — this is not the same thing as the auth token above. See [[Network Access & Security]] for how that gate works and how to enable it safely.

## See also

- [[Network Access & Security]]
- [[Core Concepts]]
- [[Settings Reference]]
- [[Environment Variables Reference]]
