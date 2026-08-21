# Providers

The provider catalog is a library of LLM backends — Anthropic, Bedrock, Vertex, a local LM Studio instance, any OpenAI-compatible endpoint — that sessions and templates can point at instead of hardcoding credentials and model IDs. Entries live in `data/providers.json` and are served to sessions through an embedded LiteLLM proxy that runs inside the webui process itself.

This page covers the catalog data model, how the embedded proxy actually routes traffic, how you manage entries in the UI, and how a session or template attaches to one — including per-tier (haiku/sonnet/opus) routing for sessions that need more than one model.

## What a provider catalog entry is

A **provider catalog entry** (`ProviderCatalogEntry` in `src/provider_catalog.py`) bundles one backend's connection details with the models it exposes:

```python
{
  "id": "bedrock-us-east",              # unique slug, referenced by sessions/templates
  "provider_type": "bedrock",           # "anthropic" | "openai" | "bedrock" | "vertex" | "lmstudio" | "azure" | "openai-compatible" | custom
  "litellm_params_template": {          # passed straight through to LiteLLM's Router
    "aws_access_key_id": "${secret:aws-key}",
    "aws_secret_access_key": "${secret:aws-secret}",
    "aws_region_name": "us-east-1"
  },
  "models": [
    {
      "id": "sonnet",                              # unique within this entry
      "litellm_model": "bedrock/anthropic.claude-3-5-sonnet-20241022-v2:0",
      "drop_params": false
    }
  ]
}
```

- `provider_type` is a free-form label (the UI offers common values as a dropdown plus a "Custom…" option) — it's descriptive only and doesn't change how the entry is processed.
- `litellm_params_template` is any dict of keys LiteLLM's `Router` accepts for that provider (API keys, region, base URL, etc.). Any string value can embed `${secret:name}` placeholders, which are resolved against the [[Secrets Vault]] at proxy build time rather than stored in plaintext.
- Each model entry has its own `id` (used to build the routing alias) and `litellm_model` (LiteLLM's own `provider/model` string), plus an optional `drop_params` flag forwarded to LiteLLM for backends that reject unsupported request parameters.
- Model IDs must be unique within an entry; entry IDs must be unique across the whole catalog.

Editing the catalog just rewrites `data/providers.json` — it doesn't restart anything on its own. Every create/update/delete sets a `pending_changes` flag until the proxy is explicitly rebuilt (see below).

## The embedded LiteLLM proxy

The webui does not shell out to a separate LiteLLM process — `LiteLLMProxyManager` (`src/litellm_proxy_manager.py`) runs LiteLLM's own ASGI app in-process as a `uvicorn.Server` task, bound to `0.0.0.0` on a configurable port (`litellm_port` in `data/providers.json`, default `4000`).

On start/rebuild, the manager:

1. Reads every catalog entry, resolves `${secret:...}` placeholders through the vault, and builds a LiteLLM `model_list` — one entry per catalog model, named with the alias `<catalog_id>--<model_id>` (`make_model_alias`, `MODEL_ALIAS_SEP = "--"`).
2. Builds a `litellm.Router` from that list and installs it as the proxy's router.
3. Registers the Anthropic-shaped `/v1/messages` endpoint explicitly at startup (LiteLLM normally lazy-loads it on first request, which the manager works around to avoid a first-request race).
4. Installs a custom auth callback (`auth_callback`) that validates a **per-session virtual API key** — minted with `register_session_key(session_id)` and formatted `lc-<uuid4hex>` — rather than a shared key. Each session only carries a key that maps back to itself in `LiteLLMProxyManager`'s in-memory registry.

For Docker-enabled sessions, the CLI inside the container is pointed at the proxy via a hostname rewrite rather than a config change: `build_hostname_rewrites()` maps `api.anthropic.com` → `cc-webui.internal:<port>`, so the CLI keeps making normal Anthropic-shaped requests and the Docker sidecar proxy (`src/docker/proxy/addon.py`) transparently redirects them to the embedded LiteLLM instance with the session's virtual key attached. This is the same sidecar described in [[Network Access & Security]] and [[Docker Isolation & Sandboxing]] for other purposes.

Rebuilding the proxy (`rebuild()`) stops the uvicorn task, re-resolves secrets, and starts a fresh one — this is how catalog edits actually take effect.

## Managing entries in Settings → Library → Providers

The **Providers** library section (`frontend/src/components/settings/sections/LibraryProvidersSection.vue`, wrapping `ProvidersTab.vue`) is where you create and edit catalog entries:

- **+ Add Provider** opens an inline form for `id` (a lowercase-slug, validated client-side and checked for collisions), `provider_type` (dropdown of known types or "Custom…"), and a key/value editor for `litellm_params_template`.
- That params editor (`LiteLLMParamsEditor.vue`) has a 🔑 button per row that opens a picker over your configured [[Secrets Vault]] entries and inserts a `${secret:name}` reference into the value field — you never type a raw secret into the provider form.
- Each provider entry is rendered as a collapsible block listing its models, with **Edit**/**Delete** on the entry and **+ Model** to add a model (`id`, `litellm_model`, `drop_params` checkbox). Models can be edited or deleted individually.
- A **status card** at the top of the section (`ProviderStatusCard.vue`) shows whether the embedded proxy is currently `running`/`stopped`, its port, live model count, last restart time, and the last error if the proxy failed to (re)start — pulled from `GET /api/provider-catalog/status`.
- Whenever the catalog has unrebuilt edits, a **pending-changes banner** (`ProviderPendingBanner.vue`) appears with a **Restart proxy now** button that calls `POST /api/provider-catalog/restart`, which rebuilds the LiteLLM proxy and clears the pending flag.

The REST surface behind all of this is `/api/provider-catalog` (`src/routers/provider_catalog.py`): `GET` to list, `POST` to create, `PUT /{entry_id}` to update, `DELETE /{entry_id}` to remove, plus `POST /restart` and `GET /status`.

## Pointing a session or template at a provider entry

Rather than hardcoding a model string, `SessionConfig` and `MinionTemplate` (the mergeable config fields shared by both — see [[Templates]] and [[Sessions]]) carry:

- `provider_catalog_id` — the catalog entry's `id`
- `provider_model_id` — a model `id` within that entry

Both are set together or left `None` (`None` means "use the SDK's normal default, Anthropic API"). In the session/template config UI, these render as two linked dropdowns — `ProviderSelectWidget.vue` (lists catalog entries, plus a "— Use default (Anthropic) —" option) and `ProviderModelSelectWidget.vue` (lists that entry's models, disabled until a provider is chosen; picking a different provider clears the model selection). When resolved, the pair is turned into the same `<catalog_id>--<model_id>` alias the proxy registered, and that alias is what actually gets sent as the `model` field to the embedded proxy.

## Per-tier model assignment

Beyond a single provider/model pair, a session can assign **different models to Claude Code's internal haiku/sonnet/opus tiers** — the CLI's own background-task model classes, not a webui-invented concept. This is issue #1469 and is real, current functionality in `src/session_config.py`, `src/session_coordinator.py`, and `src/docker/proxy/addon.py`.

Seven fields on `SessionConfig`/`MinionTemplate` drive it, and all seven are required together (or all left unset):

| Field | Purpose |
|---|---|
| `provider_haiku_catalog_id` / `provider_haiku_model_id` | Catalog entry + model used for haiku-tier requests |
| `provider_sonnet_catalog_id` / `provider_sonnet_model_id` | Catalog entry + model used for sonnet-tier requests |
| `provider_opus_catalog_id` / `provider_opus_model_id` | Catalog entry + model used for opus-tier requests |
| `provider_default_tier` | Which of `"haiku" | "sonnet" | "opus"` the session's baseline/default model maps to |

When all six ID fields plus `provider_default_tier` are set (`_all_tier_fields_set`), `session_coordinator._build_model_map()` builds a `{"haiku": alias, "sonnet": alias, "opus": alias, "default": alias}` map and registers it on the session's proxy routing entry (`register_session_routing(..., model_map=...)`).

How the tier is actually detected: on Docker-enabled sessions, the sidecar proxy addon inspects the `model` field of each outgoing request with `_TIER_REGEX = r"\b(haiku|sonnet|opus)\b"` and rewrites it to the matching tier's alias (falling back to the map's `"default"` entry if no tier word is found). This means full 3-way tier breakout currently requires `docker_enabled=True` — for a non-Docker session with tier fields set, the webui logs a warning and falls back to a single default-tier model override instead of per-tier routing, since there's no sidecar in the request path to do the rewrite.

If you only need one model for the whole session, use `provider_catalog_id`/`provider_model_id` instead — it's simpler and works identically Docker or not. Per-tier assignment is specifically for sessions where you want, say, cheap/fast haiku-tier calls routed to a different (often cheaper) backend than the session's main opus/sonnet traffic.

## See also

- [[Secrets Vault]] — where `${secret:name}` references in `litellm_params_template` resolve from
- [[Sessions]] — where `provider_catalog_id`/`provider_model_id`/tier fields ultimately take effect
- [[Templates]] — the other place these config fields live, for reuse across sessions
- [[Docker Isolation & Sandboxing]] — the sidecar proxy that makes per-tier routing and hostname rewriting work
