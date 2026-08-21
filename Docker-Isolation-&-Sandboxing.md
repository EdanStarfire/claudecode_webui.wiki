# Docker Isolation & Sandboxing

A session normally runs the Claude Code CLI as a subprocess directly on the host machine — it can read, write, and execute anywhere your user account can. This page covers the two mechanisms that change that: **Docker isolation**, which runs the session's CLI process inside a disposable container, and **OS-level sandboxing**, a separate, lighter-weight restriction the Claude Agent SDK itself provides. For how network egress is restricted once a session is Docker-isolated, see [[Network Access & Security]] — this page only covers filesystem/process isolation.

## Two independent isolation flags

`SessionConfig` (`src/session_config.py`) has two unrelated boolean toggles, both in the `isolation` [[Profiles|profile area]]:

| Field | What it does |
|---|---|
| `docker_enabled` | Runs the session's CLI process inside a Docker container instead of on the host. |
| `sandbox_enabled` (+ `sandbox_config`) | Passes `sandbox: {enabled: true, failIfUnavailable: true, ...}` to `ClaudeAgentOptions` (`src/claude_sdk.py`), turning on the SDK's own OS-level sandbox (e.g. Bubblewrap on Linux) for the CLI process wherever it runs — inside a container or directly on the host. |

They can be combined (sandboxed process running inside an already-isolated container) or used independently. `sandbox_config` lets you override/extend the default settings dict; `failIfUnavailable` is always forced to `true`, so a session configured for the sandbox refuses to silently fall back to running unsandboxed if the host can't provide one — start fails instead, surfaced as a friendly `sandbox.failIfUnavailable is set` error.

## Docker container lifecycle

Docker mode doesn't run a long-lived container that sessions attach to — each session gets its own container, launched fresh every time the SDK connects.

- **Created/started**: whenever a session transitions into `starting` (see [[Sessions]] session states) with `docker_enabled=true` and no explicit `cli_path` override, `SessionCoordinator` resolves `cli_path` to the bundled wrapper script `src/docker/claude-docker` and passes it to the SDK as the executable to launch (`resolve_docker_cli_path()` in `src/docker_utils.py`). The SDK then runs that wrapper as its subprocess for the session's entire connection — `claude-docker` builds a `docker run --rm -it ... claude-code:local` invocation, execs the container, and stays attached to it for as long as the session is `active`.
- **Stopped/removed**: because the container is launched with `--rm`, stopping or terminating the session (transitioning to `terminating`/`terminated`, or a `reset`) kills the wrapper's subprocess, which tears the container down and Docker removes it automatically — nothing to clean up by hand. The next `start_session()` call launches a brand-new container.
- **Image**: `docker_image` (default `claude-code:local`) is auto-built from `src/docker/Dockerfile` on first use if it's the default name and doesn't already exist locally; a custom image name that isn't found fails session start rather than silently building something unexpected.
- **Crash detection**: container crashes (OOM kill, segfault, Docker daemon issues) are parsed out of the wrapper's stderr and surfaced as classified errors (`Container crash detected`, `Docker image not found`, `Docker daemon is not running`, etc.) rather than a raw stack trace — see `session_coordinator.py`'s error-pattern table.
- **Session ID labeling**: every container is launched with `--label cc-webui-session-id=<id>`, which is how `find_session_container()` / `find_session_container_any_state()` (`src/docker_utils.py`) locate a session's live or exited container later — used for things like script-schedule execution inside the same container a session is already running in.

## What gets mounted, and how

The container's filesystem is intentionally narrow — only what the agent needs is bind-mounted in, everything else in the image is whatever `src/docker/Dockerfile` put there (a minimal Debian image with the Claude Code CLI installed for a non-root `claude` user).

| Host path | Container path | Mode | Purpose |
|---|---|---|---|
| Session working directory | Same absolute path | rw | The project/workspace the agent actually works on — mounted at the identical host path so file paths behave the same whether or not Docker is on. |
| `<session_dir>/docker_claude_data/{projects,todos,tasks,plans,debug,shell-snapshots,session-env,downloads}` | `<home>/.claude/<subdir>` | rw | Persistent Claude CLI session state, so `--resume` works across container restarts. |
| `<session_dir>/{resources,attachments,history}` | Same absolute path | ro | MCP-registered resources, user-uploaded attachments, and distilled history the agent needs to `Read` but never needs to modify. |
| Global skills dir | `<home>/.claude/skills` | ro | The synced default/custom skill set (see [[Templates]]) — mounted read-only from the real directory, not the symlink tree, to avoid broken links inside the container. |
| `<session_dir>/tmp` | `/tmp` | rw | Session-scoped `/tmp`, so container-side temp files are host-visible and get cleaned up with the rest of the session's data. |
| `docker_extra_mounts` entries | As specified | as specified | Arbitrary additional `host:container[:ro]` mounts a template/session config adds on top (e.g. issue #759 memory directories). |
| Delivery-secret files (proxy mode) | `/etc/proxy/...` or wherever `inject_file` specifies | ro | Typed-secret values rendered to a file and mounted in — see [[Secrets Vault]]. |

A non-Docker session, by contrast, doesn't mount anything — it just runs with the working directory and host filesystem it was already given; there's no read-only/read-write split to speak of because it's not sandboxed at the filesystem level at all.

`docker_home_directory` (default `/home/claude`) lets a custom image use a different home path; when set, the `.claude/` subdirectory mounts above are rewritten to match it.

## Resource limits

The `claude-docker` wrapper script supports container resource limits via environment variables — `CLAUDE_DOCKER_MEMORY_LIMIT` (passed as `docker run --memory=...`, unset/unlimited by default) and `CLAUDE_DOCKER_SHM_SIZE` (`--shm-size`, defaulting to `256m` for Chromium/browser-tool stability). As of this writing, **neither is exposed as a per-session `SessionConfig` field or in the Settings UI** — they're only configurable by setting the corresponding environment variable in the WebUI server's own process environment before it starts a session, which applies to every Docker session it launches rather than per-session. There is no CPU limit and no wall-clock execution timeout enforced by Docker isolation itself.

## Network isolation (brief)

Enabling `docker_proxy_enabled` alongside `docker_enabled` launches a dedicated proxy sidecar container per session and routes the agent container's network namespace through it — transparent DNAT interception, CoreDNS-based domain allowlisting, and TLS interception for secret injection into outbound requests. That's the full subject of [[Network Access & Security]]; this page just notes that Docker isolation and network isolation are separate opt-in toggles (`docker_enabled` vs. `docker_proxy_enabled`) — you can run a session in a container with unrestricted host networking, or with the proxy sidecar locking egress down to an allowlist.

## The "Safe Sandbox" template

Despite the name, the built-in **Safe Sandbox** template (`src/default_templates/safe_sandbox.json`, see [[Templates]]) does **not** turn on `docker_enabled` or `sandbox_enabled` — its config is:

```json
{
  "name": "Safe Sandbox",
  "permission_mode": "default",
  "allowed_tools": ["Read"],
  "role": "Read-only analyst"
}
```

Its safety comes entirely from the [[Permissions|permissions]] layer, not container/OS isolation: `permission_mode: "default"` means every tool call is prompted for individually, and `allowed_tools: ["Read"]` restricts the agent to read-only filesystem access regardless of what it's prompted for. It's a good starting point for low-trust experimentation, but if you also want filesystem/network containment (e.g. to protect the host from a misbehaving or adversarial prompt), combine it with `docker_enabled` (and `docker_proxy_enabled`) explicitly — Safe Sandbox alone only restricts *what tools can be called*, not *where the process can reach*. See [[Permissions]] for how `permission_mode` and `allowed_tools` actually work.

## Security boundaries

- A **Docker-isolated session** can only touch the host filesystem through its explicit mounts (working directory, the read-only `resources`/`attachments`/`history` dirs, skills, `/tmp`, and anything in `docker_extra_mounts`) — it cannot read or write arbitrary host paths outside those mounts, and it runs as a non-root `claude` user inside the container.
- A **non-Docker session** runs as your own user directly on the host with no such boundary — it has the same filesystem/process reach you do, which is the tradeoff the [[Network Access & Security]] page's opening warning is about.
- `env_scrub_enabled` (also in the `isolation` area) strips API keys and cloud credentials from subprocess environments regardless of Docker mode — a lighter-weight, non-container mitigation for the case where you can't or don't want to run the full container.
- `bare_mode` skips hooks, LSP, plugin sync, and skill directory walks — reduces what runs around the agent's own tool calls, independent of container isolation.
- `sandbox_enabled`'s OS-level sandbox and Docker's container isolation are complementary, not redundant: the sandbox restricts what the CLI process itself can do to its *own* environment (wherever that is), while Docker restricts what environment it's even running in.

## See also

- [[Network Access & Security]] — the proxy sidecar, transparent port 8080, and cert mounting for network isolation
- [[Permissions]] — permission modes and tool allow/deny rules, including what actually makes "Safe Sandbox" safe
- [[Sessions]] — session states and the start/stop lifecycle a container is created and removed against
- [[Templates]] and [[Profiles]] — where `docker_enabled`/`sandbox_enabled` and the rest of the `isolation` area actually get set
- [[Secrets Vault]] — how typed secrets get delivered into a Docker-isolated session
