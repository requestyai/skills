---
name: requesty-auto-routing
description: Set up Requesty Auto Routing (beta), where a decision model reads the first message of each conversation and sends it to the right model, so easy requests go to a fast cheap model and hard ones to the strongest. Covers classifiers, writing the question and route labels, confidence threshold and fallback, session pinning with trace_id, testing with Try it, and creating the policy through the Management API. Use this skill when the user wants to cut cost without losing quality on hard tasks, route by task difficulty, pick a model per request automatically, build a model router or classifier, or mentions auto routing, decision models or smart routing.
---

# Requesty Auto Routing

An Auto policy is a routing policy with a classifier in front. You call it like any policy (`model="policy/<name>"`); the classifier picks the route once per conversation.

## How it works

1. On the first request of a conversation, only the **first user message** goes to the classifier (no system prompt, later turns or tool results).
2. The classifier answers one multiple-choice question: your **question**, with each **route label** as an option, and returns a probability per label.
3. The top label wins if it reaches the **confidence threshold**. Otherwise, or if the classifier errors, the **fallback** model is used. Requests are never blocked by the classifier.
4. The choice is pinned for 60 minutes per conversation (by `trace_id` if sent), so the model never switches mid-task and prompt caches keep working.

The classifier adds one short call at the start of a session, nothing after.

## Classifiers

| Classifier | Notes |
|---|---|
| `typesafe/jev-1.14.0` | Strongest on coding prompts in Requesty's internal tests |
| `cloudflare/clef` | Fast, also reads images |
| `cloudflare/clef-flash` | Smaller, faster |
| `azure/decision-1` | Available in EU regions |

Only classifiers approved for the organization are listed. Live list: `GET https://router.requesty.ai/v1/models/decision`.

## Create one

Console: https://app.requesty.ai/routing-policies/auto > **New** (admins only). Templates: *Coding: size of the change*, *Support triage*, *Reasoning depth*.

1. Pick the classifier.
2. Write the question: a sentence or two of context, then the question, e.g. "What kind of change is this?".
3. Add routes: a **label** (the category the classifier matches) and a **target** (any model, or a fallback, load balancing or latency policy; not another Auto policy).
4. Set the fallback to your safest model and the threshold (start at 50%).
5. Save and call `policy/<name>`.

Or with the Management API (`POST https://api-v2.requesty.ai/v1/manage/policy`, admin key):

```json
{
  "name": "auto-coder",
  "scope": "POLICY_SCOPE_ORGANIZATION",
  "config": {
    "decision": {
      "models": [{ "model": "typesafe/jev-1.14.0" }],
      "instruction": "What kind of change is this?",
      "branches": {
        "small fix or question about existing code": "anthropic/claude-haiku-5-5",
        "new feature across several files": "anthropic/claude-opus-5-5"
      },
      "default_model": "anthropic/claude-opus-5-5",
      "min_threshold": 0.5
    }
  }
}
```

A target can also be an existing policy as `policy/<name>`; create that policy first.

## Use it

```python
response = client.chat.completions.create(
    model="policy/auto-coder",
    messages=[{"role": "user", "content": "Add a created_at field to the Invoice struct"}],
    extra_body={"requesty": {"trace_id": "session-8f2c"}},   # one stable ID per session
)
print(response.model)   # the model the route picked
```

Claude Code: `ANTHROPIC_MODEL=policy/auto-coder`. Works on Chat Completions, Messages and Responses, with streaming and tools.

## Example: coding agent router

| Route label | Model |
|---|---|
| additive: new field, constant, helper, adapter or endpoint following an existing pattern | `anthropic/claude-haiku-5-5` |
| changes existing behaviour in one place | `anthropic/claude-sonnet-5-5` |
| changes existing behaviour in several places that must all match | `anthropic/claude-opus-5-5` |
| rename, move or refactor with no behaviour change | `anthropic/claude-opus-5-5` |
| Fallback (below 50%) | `anthropic/claude-opus-5-5` |

## Writing good routes

- Describe the request, never the model. The classifier does not see model names.
- Keep labels distinct; overlapping labels split probability and push traffic to the fallback.
- Put the strongest model on the fallback.
- Short context beats long instructions or worked examples.
- Test with real first messages from logs, including any system reminders the client prepends: that is what the classifier sees.

## Test before shipping

Each policy has a **Try it** panel: enter a first message, run several classifiers, compare **Consensus** and **Spread** against the threshold, and pick Global or a regional router. Only classifiers are called, so it costs a fraction of a cent.

## Links

- Auto routing: https://docs.requesty.ai/features/auto-routing
- Decision models: https://docs.requesty.ai/features/decisions
