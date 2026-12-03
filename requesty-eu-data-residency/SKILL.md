---
name: requesty-eu-data-residency
description: Keep AI requests inside the EU with Requesty, covering both Requesty's own processing (the Frankfurt router.eu.requesty.ai endpoint) and model inference (@eu managed policies and EU-region model IDs), plus organization-wide enforcement, EU-only fallback policies and coding agent setup. Use this skill when the user asks about GDPR, EU data residency, sovereign AI, keeping prompts in Europe, EU-hosted Claude/GPT/Gemini, Frankfurt, restricting an organization to EU models, or proving that requests stayed in the EU.
---

# EU Data Residency with Requesty

EU residency has two layers. Both must be set, or data can leave the EU.

| Layer | What it covers | How to enable |
|---|---|---|
| Requesty processing | Routing, logging, caching, analytics | Base URL `https://router.eu.requesty.ai` (Frankfurt, AWS `eu-central-1`) |
| Model inference | Where the model runs | Use an EU model: an `@eu` managed policy or an EU-region model ID |

A global model such as `anthropic/claude-sonnet-5-5` sent to the EU endpoint is still forwarded outside the EU for inference.

## Endpoints

| Protocol | EU endpoint |
|---|---|
| OpenAI-compatible | `https://router.eu.requesty.ai/v1` |
| Anthropic-compatible | `https://router.eu.requesty.ai` (no `/v1`) |

Same API key and request format as the global router. Other regions: `router.us.requesty.ai`, `router.ap.requesty.ai`.

## Quick start

```python
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["REQUESTY_API_KEY"],
    base_url="https://router.eu.requesty.ai/v1",
)
response = client.chat.completions.create(
    model="claude-sonnet-5-5@eu",   # EU-hosted endpoints only, with failover between them
    messages=[{"role": "user", "content": "Hello from Europe"}],
)
```

```python
import anthropic

client = anthropic.Anthropic(
    api_key=os.environ["REQUESTY_API_KEY"],
    base_url="https://router.eu.requesty.ai",
)
```

## EU model IDs

- **Managed policies with `@eu`**: e.g. `claude-sonnet-5-5@eu`, `claude-opus-5-5@eu`, `gpt-6-luna@eu`. Route only to EU endpoints and fail over between them. Prefer these.
- **AWS Bedrock**: `@eu-central-1`, `@eu-west-1`, `@eu-north-1`, e.g. `bedrock/claude-sonnet-5-5@eu-central-1`.
- **Google Vertex**: `@eu`, e.g. `vertex/gemini-3.5-flash@eu`.
- **Azure**: `@francecentral`, `@swedencentral`.
- **Mistral**: EU-hosted by default.

Find the full list in the Model Library (https://app.requesty.ai/model-library) with the Regions filter set to EU regions.

## Enforce it for the whole organization

Per-request settings can be forgotten. For a guarantee:

1. **Restrict the serving region**: Compliance page (https://app.requesty.ai/compliance) > Serving region > Restrict regions > EU. Requests to the global, US or AP routers are then rejected. Admin only.
2. **Approve only EU models**: Model Library > filter Regions to EU > select > Add Selected to Approved Models. Adding does not remove existing approvals: switch the status filter to *Approved* and remove every non-EU model (or set the full list with `POST /v1/manage/org/approved-model`, which replaces it). Requests for any other model are then rejected with `403 Provider blocked by policy`.
3. Optionally attach an **EU-only access list** to specific groups or keys if only part of the organization needs the guarantee (see the `requesty-management-api` skill).

## EU-only fallback policy

Every fallback must also be EU-hosted, otherwise a provider outage silently moves traffic out of the EU.

| Priority | Model | Retries |
|---|---|---|
| 1 | `bedrock/claude-sonnet-5-5@eu-central-1` | 2 |
| 2 | `bedrock/claude-sonnet-5-5@eu-west-1` | 2 |
| 3 | `bedrock/claude-haiku-5-5@eu-central-1` | 1 |

Create it at https://app.requesty.ai/routing-policies and call `model="policy/<name>"`. The `@eu` managed policies already do this for you.

## Coding agents

```bash
export ANTHROPIC_BASE_URL=https://router.eu.requesty.ai
export ANTHROPIC_AUTH_TOKEN=$REQUESTY_API_KEY
export ANTHROPIC_MODEL=claude-sonnet-5-5@eu
claude
```

OpenCode and Kilo Code: set `baseURL` to `https://router.eu.requesty.ai/v1` and use `@eu` models. OpenClaw: set the EU router with `openclaw config set models.providers.requesty.baseUrl https://router.eu.requesty.ai/v1/`, and because OpenClaw drops `@` suffixes, put EU models in a routing policy and use `requesty/policy/<name>`.

## Compliance

Requesty is GDPR compliant with a DPA available, and SOC 2 Type I certified (Type II audit in progress). Details: https://trust.requesty.ai

## Other data controls to mention

- BYOK: a provider key can point at a regional endpoint, e.g. OpenAI `https://eu.api.openai.com/v1` (see the `requesty-byok` skill).
- Guardrails can mask PII before it reaches any model (see the `requesty-guardrails` skill).
- Logging and Zero Data Retention are set in the Admin Panel (https://app.requesty.ai/admin-panel). With logging off, prompts and responses are not stored.

## Verify

Check the request in https://app.requesty.ai/logs: the model and provider region should be EU. An admin can download an evidence report from the Compliance page (select **Regenerate** after changing a setting).

## Links

- EU routing: https://docs.requesty.ai/features/eu-routing
- Data privacy: https://docs.requesty.ai/features/data-privacy
- Compliance report: https://docs.requesty.ai/features/compliance-report
- Guide: https://www.requesty.ai/guides/eu-ai-data-residency-sovereign-ai
