---
name: requesty-byok
description: Use your own provider API keys (BYOK) with Requesty for OpenAI, Anthropic, Amazon Bedrock, Azure AI Foundry, Google AI Studio, Vertex AI, Mistral and xAI, including regional endpoints and mixing your keys with Requesty capacity in fallback policies. Use this skill when the user wants to bring their own OpenAI or Anthropic key, use existing cloud credits or committed spend, route through their own Bedrock, Azure or Vertex account, use an OpenAI data-residency endpoint, or sees "Routing policy uses forbidden models or BYOK is missing".
---

# Bring Your Own Keys (BYOK)

Add your own provider keys to Requesty so requests run on your provider account and billing, while keeping Requesty's routing, failover, analytics and controls.

Add keys at https://app.requesty.ai/byoks: pick the provider, paste the key, accept the terms.

## Supported providers

| Provider | What to enter | Notes |
|---|---|---|
| OpenAI | API key, optional Endpoint URL | Endpoint for data residency projects, e.g. `https://eu.api.openai.com/v1`. Must be https, a regional `api.openai.com` host, ending in `/v1`. Empty = global API. |
| Anthropic | API key | |
| Amazon Bedrock | Bedrock API key + Region | **All Regions**, or one region (`us-east-1`, `eu-central-1`). Other regions keep using Requesty capacity. |
| Azure AI Foundry | API key + region + Endpoint URL | Regions `eastus2`, `francecentral`, `swedencentral`. URL like `https://your-resource.openai.azure.com/openai/v1`. |
| Google AI Studio | API key | Does not cover Vertex AI. |
| Vertex AI | Service account key | Add separately from AI Studio. |
| Mistral AI | API key | |
| xAI | API key | |

At most one key per provider per organization.

## Using your keys in a policy

Your keys are chosen per model inside a routing policy:

1. Create or edit a fallback policy at https://app.requesty.ai/routing-policies.
2. For each model in the chain, pick the key selection:

| Option | Behaviour |
|---|---|
| Requesty provided key | Requesty capacity only (default) |
| My own key | Your BYOK credentials only |
| Requesty first, then mine | Falls back to your key if Requesty capacity fails |
| Mine first, then Requesty | Prefers your key, falls back to Requesty capacity |

3. Call the policy: `model="policy/<name>"`.

Common patterns:

| Goal | Chain |
|---|---|
| Spend your committed cloud credits first, never fail | Bedrock model with **Mine first, then Requesty** |
| Keep your OpenAI enterprise terms | 1. Your OpenAI key, 2. Your Azure key |
| Your rate limits are low | **Requesty first, then mine** |

Mixing your key with Requesty capacity gives you failover when your own account hits rate limits or quota.

## Errors

| Error | Cause | Fix |
|---|---|---|
| `422 Routing policy uses forbidden models or BYOK is missing` | The policy uses BYOK for a provider with no key, or every model is outside the key's access list | Add the provider key at /byoks, or add the models to the access list |
| Provider `401`/`403` passed through | Your provider key is invalid, expired or lacks model access | Rotate the key at /byoks; check model access in the provider console |
| Provider `429` | Your provider account's limits | Add a Requesty-capacity fallback, or raise limits with the provider |

## Good to know

- Requests on your key still appear in Requesty logs and analytics, with cost tracked per key, user and group.
- The admin console shows who added or updated each key.
- BYOK is useful for provider free tiers and for model versions only your account can access.

## Links

- BYOK docs: https://docs.requesty.ai/features/bring-your-own-keys
- Fallback policies: https://docs.requesty.ai/features/fallback-policies
