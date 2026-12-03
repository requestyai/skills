---
name: requesty-advanced-routing
description: "Set up Requesty Advanced Routing policies, which rank the models in a policy on every request by a weighted mix of speed, price and reliability from live performance data, then fall back down the ranking on failure. Covers the presets (Cheapest, Balanced, Fastest, Most reliable), custom weights, the best_balance Management API config and session stickiness. Use this skill when the user wants the cheapest model that is still reliable, wants to trade off latency against cost, asks for a balanced or best-value routing policy, wants routing that adapts to live provider performance, or compares advanced routing with latency or fallback policies."
---

# Requesty Advanced Routing

An Advanced policy orders its models for every request by a balance of **speed**, **price** and **reliability** that you choose. Requesty scores each model with live data, tries the best one first and falls back down the ranking if a request fails.

## How it works

1. Requesty tracks each model's recent latency, success rate and the price its requests were recently charged after prompt caching, across all router traffic.
2. Each model gets a score, lower is better:

   ```
   score = latency^speed × price^price × (1 / success_rate)^reliability
   ```

   Each exponent is a weight you set (0 to 3). A weight of 0 ignores that factor.
3. The request goes to the lowest score. On failure the router tries the next model in the ranking.

Only ratios between models matter: with all weights at 1, a model twice as expensive is penalised as much as a model twice as slow.

## Presets

| Preset | Speed | Price | Reliability | Use for |
|---|---|---|---|---|
| Cheapest | 0 | 1 | 1 | Batch jobs, background tasks |
| Balanced (default) | 1 | 1 | 1 | General production traffic |
| Fastest | 1 | 0 | 1 | Chat UIs, coding agents |
| Most reliable | 0.5 | 0.5 | 2 | Critical paths where failures cost more than tokens |

## Create one

Console: https://app.requesty.ai/routing-policies > **Create Policy** > **Advanced**. Pick a preset or move the sliders (at least one weight above 0), then add models. The order you add them does not matter. The editor previews the current ranking with each model's latency, success rate and price.

Management API (`POST https://api-v2.requesty.ai/v1/manage/policy`, admin key):

```json
{
  "name": "balanced-sonnet",
  "scope": "POLICY_SCOPE_ORGANIZATION",
  "config": {
    "best_balance": {
      "models": [
        { "model": "anthropic/claude-sonnet-5-5", "key": "POLICY_KEY_NON_BYOK_ONLY" },
        { "model": "bedrock/claude-sonnet-5-5@eu-central-1", "key": "POLICY_KEY_NON_BYOK_ONLY" }
      ],
      "latency_weight": 1,
      "price_weight": 1,
      "reliability_weight": 1
    }
  }
}
```

Weights must not be negative and at least one must be above 0. See the Create Policy schema for the other `key` options (BYOK).

## Use it

```python
response = client.chat.completions.create(
    model="policy/balanced-sonnet",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.model)   # the model that served the request
```

## Picking models for the policy

- Put the same model from several providers in one policy (e.g. Anthropic, Bedrock and Vertex Claude) for provider-level balancing.
- Mix model tiers only if any of them is acceptable for every request; for "cheap unless the task is hard", use auto routing instead (see `requesty-auto-routing`).
- For EU residency, add only EU-hosted models (see `requesty-eu-data-residency`).

## Good to know

- Price is the recently charged price, so caching is taken into account. Free models are ranked at the price of the cheapest paid model in the policy.
- A model with no latency data is ranked as slow but still gets a small share of traffic so the router can learn it.
- Requests that share a `trace_id` or session stay on the model the conversation started on, so prompt caches keep working.

## Which policy type?

| Need | Policy |
|---|---|
| Fixed priority order | Fallback |
| Fixed traffic split, A/B tests | Load balancing |
| Fastest only | Latency |
| Weighted speed, price and reliability | Advanced |
| Different model per kind of request | Auto |
| Zero setup | Managed policy (bare model name) |

## Links

- Advanced routing: https://docs.requesty.ai/features/advanced-routing
- Latency routing: https://docs.requesty.ai/features/latency-routing
