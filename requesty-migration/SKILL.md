---
name: requesty-migration
description: Migrate an application or coding agent to Requesty from OpenRouter, LiteLLM, a self-hosted proxy, or direct OpenAI/Anthropic/Bedrock/Azure calls. Covers swapping the base URL and key, mapping model IDs, replacing fallback and load-balancing config with Requesty routing policies, moving headers and metadata, and a safe cutover plan. Use this skill when the user wants to switch from OpenRouter or LiteLLM to Requesty, replace their LLM proxy or gateway, consolidate provider SDKs, or asks how hard it is to move to Requesty.
---

# Migrating to Requesty

Requesty speaks the OpenAI API at `https://router.requesty.ai/v1` and the Anthropic Messages API at `https://router.requesty.ai`. Most migrations are a base URL, a key and model IDs.

## 1. Inventory

Search the codebase for what to change:

```bash
grep -rnE "openrouter\.ai|litellm|api\.openai\.com|api\.anthropic\.com|base_url|baseURL|OPENROUTER_API_KEY|LITELLM" .
```

Note every model ID, any fallback or load-balancing config, and any custom headers.

## 2. Swap base URL and key

| From | Change |
|---|---|
| OpenRouter (`https://openrouter.ai/api/v1`) | `base_url="https://router.requesty.ai/v1"`, Requesty key |
| OpenAI SDK direct | Same as above |
| Anthropic SDK direct | `base_url="https://router.requesty.ai"` (no `/v1`), Requesty key |
| LiteLLM SDK | Keep LiteLLM, point it at Requesty as an OpenAI-compatible endpoint: `model="openai/<requesty-model-id>"`, `api_base="https://router.requesty.ai/v1"`, `api_key=<Requesty key>` |
| LiteLLM proxy | Point clients straight at Requesty and retire the proxy, or set Requesty as the proxy's single upstream during the transition |

Optional OpenRouter-style attribution headers keep working: `HTTP-Referer` and `X-Title` appear in Requesty analytics.

## 3. Map model IDs

Requesty IDs come in three forms:

- Managed policy (bare name, e.g. `claude-sonnet-5-5`, `gpt-6-sol`): best provider per request with failover. The usual replacement.
- Pinned `provider/model` (e.g. `anthropic/claude-sonnet-5-5`, `bedrock/claude-sonnet-5-5@eu-central-1`).
- `policy/<name>` for your own routing policies.

IDs are not always spelled the same as on other gateways (version separators, dates, provider prefixes). Never guess: fetch the catalog and match.

```bash
curl -s https://router.requesty.ai/v1/models/managed | jq -r '.data[].id'
curl -s https://router.requesty.ai/v1/models -H "Authorization: Bearer $REQUESTY_API_KEY" | jq -r '.data[].id'
```

Put the mapping in one config constant rather than scattering IDs.

## 4. Replace routing config

| Old | Requesty |
|---|---|
| OpenRouter `models: [...]` fallback list or provider ordering | A managed policy, or a fallback policy at https://app.requesty.ai/routing-policies |
| LiteLLM Router `fallbacks` | Fallback policy |
| LiteLLM `routing_strategy` weighted / simple-shuffle | Load balancing policy |
| LiteLLM `latency-based-routing` | Latency policy |
| Your own retry loop around 429/5xx | Managed or fallback policy (Requesty fails over on 429, 502, 503, 529) |
| Per-request "cheap vs strong model" logic | Auto routing policy (see `requesty-auto-routing`) |

Then use `model="policy/<name>"`. Routing changes no longer need a deploy.

## 5. Move controls

- Provider keys you used through the old gateway: add them as BYOK (see `requesty-byok`).
- Per-user or per-team budgets and keys: groups, key limits and access lists (see `requesty-management-api`).
- Request metadata and tags: `X-Requesty-*` headers or `requesty` request metadata (see `requesty-observability`).
- EU or data residency needs: `router.eu.requesty.ai` and `@eu` models (see `requesty-eu-data-residency`).

## 6. Cut over safely

1. Run a smoke test per model ID: one short request each, check status and `response.model`.
2. Shadow or split traffic behind a feature flag: start at 5 to 10%, compare error rate, latency and cost in https://app.requesty.ai/analytics.
3. Ramp to 100%, keep the old config for one release, then remove it.
4. Remove old keys from env files and CI secrets.

## Common problems

| Symptom | Fix |
|---|---|
| `404 Provider and/or model not supported` | ID not mapped; fetch the catalog and match |
| `400 Invalid model, expected "provider/model"` | Old-gateway ID format; use a managed name or `provider/model` |
| `403 Provider blocked by policy` | The org restricts models; use an approved one |
| Anthropic SDK 404 | Base URL must be `https://router.requesty.ai` without `/v1` |

## Links

- Quickstart: https://docs.requesty.ai/quickstart
- Managed policies: https://docs.requesty.ai/features/managed-policies
- Fallback policies: https://docs.requesty.ai/features/fallback-policies
