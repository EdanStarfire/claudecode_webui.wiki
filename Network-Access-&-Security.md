# Network Access & Security

Claude WebUI defaults to localhost-only. Making it reachable from your LAN (or further) requires two separate things to line up: a config file gate, and (usually) an auth token. This page covers both.

## Why this is gated at all

A session in this app has the same practical capabilities as a local Claude Code CLI session running as you: it can read/write files, run shell commands, and generally act with your machine privileges. If the web UI is reachable from your network without protection, anyone who can reach that port can potentially get command execution as you. The network-binding gate exists specifically to stop that from happening by accident — e.g. someone running `--host 0.0.0.0` on a whim without thinking about who else is on that network.

This is intentional friction, not a bug or an oversight. If you find yourself wanting to bypass it quickly, that's the point at which you should stop and actually think about your exposure.

## The config gate

The gate lives in the app config file:

```
~/.config/cc_webui/config.json
```

(created automatically on first run, with safe defaults). The relevant section:

```json
{
  "networking": {
    "allow_network_binding": false,
    "acknowledged_risk": false
  }
}
```

Both `allow_network_binding` **and** `acknowledged_risk` must be `true` for a non-localhost bind to be permitted. If you start the server with `--host` set to anything other than `127.0.0.1`, `localhost`, or `::1` while either flag is `false`, startup is refused outright with an explanatory error, and the process exits — it does not silently fall back to localhost.

There are two separate booleans (rather than one) specifically so that "I turned this on" and "I understand what that means" aren't collapsible into a single accidental flip — e.g. from a config templating tool or a copy-pasted settings blob that only sets one of them.

## Enabling it

1. Edit `~/.config/cc_webui/config.json` and set both fields under `networking`:

   ```json
   {
     "networking": {
       "allow_network_binding": true,
       "acknowledged_risk": true
     }
   }
   ```

2. Start (or restart) the server with a non-localhost bind:

   ```bash
   uv run python main.py --host=0.0.0.0
   ```

3. Confirm the console shows `AUTHENTICATION ENABLED` and note the printed token/URL (see below).

If you skip step 1, step 2 will fail with a printed warning pointing back at this config file and exactly which two fields to set.

## Token-based authentication

Once you're bound to a non-localhost address, authentication turns on automatically (unless you explicitly opt out — see below). There is no username/password model; access is gated entirely by a bearer-style token appended to the URL as a query parameter:

```
http://<host>:<port>/?token=<token>
```

The token is either:

- **Randomly generated at startup** (a fresh `secrets.token_urlsafe(32)` value every run) and printed once to the console, or
- **Fixed**, if you pass `--token=<your-token>` on the command line — useful for a stable bookmarkable URL, but treat that value like a password (don't commit it, don't put it in a public process list on a shared host).

Auth behavior is derived from the bind address unless overridden:

| Situation | Auth enabled? |
|---|---|
| Bound to `127.0.0.1` / `localhost` / `::1` (default) | No, unless `--force-auth` |
| Bound to any other host | Yes, unless `--no-auth` |
| `--force-auth` passed | Always yes, regardless of bind address |
| `--no-auth` passed | Always no, regardless of bind address (not recommended for non-localhost binds) |

There's no session/cookie login flow and no per-user accounts — this is a single shared token for the whole instance, appropriate for a self-hosted single-operator (or trusted small-team) deployment, not a multi-tenant service.

## Practical guidance

- Prefer not exposing the server to the open internet directly. If you need remote access, put it behind a VPN, SSH tunnel, or a reverse proxy you already trust, rather than binding `0.0.0.0` and relying on the token alone.
- Treat the printed/generated token as a credential: don't paste it into shared logs, screenshots, or issue trackers.
- If you rotate a fixed `--token=` value, existing bookmarked URLs stop working until updated.

## See also

- [[Installation]]
- [[Settings Reference]]
- [[Environment Variables Reference]]
- [[Docker Isolation & Sandboxing]]
