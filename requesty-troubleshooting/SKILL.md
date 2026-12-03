---
name: requesty-troubleshooting
description: Diagnose and fix failed Requesty requests by mapping HTTP status codes and error messages (401, 402, 403, 404, 412, 413, 422, 424, 429, 499, 5xx, 529, context length and guardrail errors) to their cause and fix, and decide whether to retry, fail over or change the request. Use this skill when a request through router.requesty.ai fails, the user pastes a Requesty error, a coding agent stops working after switching to Requesty, the user asks why they get "Provider blocked by policy", "Routing policy is unknown", "Invalid model", "Insufficient balance" or "Reached monthly spend limit", or wants a retry strategy.
---

# Troubleshooting Requesty Errors

Every error is JSON with an `origin`:

```json
{ "error": { "origin": "router", "message": "Provider and/or model not supported" } }
```

- `router`: Requesty rejected the request. Fix the request, key or settings; retrying will not help.
- `provider`: the upstream model provider failed. Retry with backoff, or let a routing policy fail over.

Every response has an `x-request-id` header. Include it when contacting support@requesty.ai.

## Status code map

| Code | Message (abridged) | Cause | Fix |
|---|---|---|---|
| 400 | Invalid model, expected "provider/model" | Malformed model ID | Use a managed name (`claude-sonnet-5-5`), `provider/model`, or `policy/<name>` |
| 400 | Routing policy is unknown | `policy/<name>` does not exist in this org | Check the name at https://app.requesty.ai/routing-policies |
| 400 | Invalid request format / body is empty | Bad JSON or missing `model`/`messages` | Validate the body against the API reference |
| 400 | Invalid model params | Bad region suffix or reasoning setting | Check the model's supported params |
| 400 | Your input is N tokens, which exceeds... | Context window exceeded | Trim history, lower `max_tokens`, or use a larger-context model |
| 400 | max_tokens must be greater than thinking.budget_tokens | Thinking budget too large | Raise `max_tokens` or lower the budget |
| 400 | Request violated security policy | A guardrail with the block action fired | Change the content or the guardrail settings |
| 401 | Unauthorized | Missing or empty `Authorization` header | Send `Authorization: Bearer <key>` |
| 402 | Insufficient balance | Org balance exhausted | Top up at https://app.requesty.ai/settings |
| 403 | Invalid authorization token | Wrong, revoked or expired key, often a provider key in place of the Requesty key | Use a Requesty key from https://app.requesty.ai/api-keys |
| 403 | Provider blocked by policy | Model not in approved models or the key's access list | Use an allowed model (`GET /v1/models` with the same key) or ask an admin |
| 403 | Requests from this IP address are not allowed | Allowed IPs is on | Call from an allowed IP, or an admin adds it on the Compliance page |
| 404 | Provider and/or model not supported | Model ID does not exist | Check spelling against the Model Library |
| 412 | Reached monthly spend limit for API key | Key or group budget hit | Wait for the cycle, or an admin raises the limit |
| 413 | Request body exceeds the size limit | Body over 50 MB (32 MB transcriptions, 20 MB image edits) | Send fewer or smaller files, drop old base64 images from history |
| 422 | Routing policy uses forbidden models or BYOK is missing | Every policy model is blocked, or BYOK key missing | Fix the access list or add the provider key |
| 424 | Invalid provider response format / missing usage | Transient provider issue | Retry |
| 429 | Too many requests (`provider`) | Upstream rate limit | Back off, or use a fallback policy |
| 429 | Organization reached its limit of concurrent requests | In-flight limit (balance x tier multiplier) | Reduce parallelism, top up, or contact support |
| 429 | User-level limit of concurrent requests | User, group or service account in-flight limit | Reduce parallelism, or an admin raises it |
| 499 | Client closed connection / stream interrupted | Client timeout or network drop | Raise client timeout, keep streams open, retry |
| 500 | Internal server error / Smart routing failed / Routing policy is corrupted | Router-side failure | Retry once; re-create a corrupted policy; then support |
| 502, 503, 504 | Provider is down / timed out | Upstream outage or timeout | Retry with backoff, or fail over |
| 529 | The provider is overloaded | Upstream overload, common on Anthropic | Retry with backoff, or fail over |

## Retry strategy

Retry only 429, 502, 503, 504 and 529 (and 500 once). Never retry 400, 401, 402, 403, 404, 412 or 422.

```python
import random, time

def call_with_retry(fn, max_retries=3, base=1.0):
    for attempt in range(max_retries + 1):
        try:
            return fn()
        except Exception as e:
            status = getattr(e, "status_code", 0)
            if status not in (429, 502, 503, 504, 529) or attempt == max_retries:
                raise
            delay = base * 2 ** attempt + random.uniform(0, 0.5)
            retry_after = getattr(e, "headers", {}).get("Retry-After")
            if retry_after:
                delay = max(delay, float(retry_after))
            time.sleep(delay)
```

Better: use a managed policy (bare model name) or a fallback policy. Requesty retries provider 429, 502, 503 and 529 on the next model, and the app never sees the error.

## Coding agent checklist

| Symptom | Check |
|---|---|
| Claude Code 401/403 | `ANTHROPIC_AUTH_TOKEN` is the Requesty key; base URL is `https://router.requesty.ai` with no `/v1` |
| Codex 401 | `requires_openai_auth = true` in the provider block and the key in `~/.codex/auth.json` |
| Codex 400 Bad Request | `model_supports_reasoning_summaries = false` at the top level of `config.toml` |
| Cursor "Invalid API key" | Requesty key in the OpenAI field, override URL ends with `/v1` |
| OpenCode/Kilo "Model not found" or "Unexpected server error" on `policy/...` | Declare the policy under `provider.requesty.models` |
| OpenClaw ignores `@eu` | OpenClaw strips `@...`; use an EU routing policy |

## Find the failing request

Open https://app.requesty.ai/logs and filter by status code. Group by `status_code` in analytics to see which errors cost the most.

## Links

- Error codes: https://docs.requesty.ai/features/error-codes
- In-flight limits: https://docs.requesty.ai/features/in-flight-rate-limits
- Spend limits: https://docs.requesty.ai/features/api-limits
- Status: https://status.requesty.ai
