---
name: requesty-coding-agents
description: Point AI coding agents at Requesty so they get 600+ models, failover and cost tracking through one API key. Covers the Requesty CLI, Claude Code, OpenAI Codex, Cursor, OpenCode, Kilo Code, OpenClaw, Hermes and Cline/Roo Code, including the step where routing policies must be declared before the agent accepts them. Use this skill when the user wants to run a coding agent through Requesty, set ANTHROPIC_BASE_URL or a custom OpenAI base URL, switch their coding agent's model, use a policy/ model in a coding agent, or fix a coding agent that fails after pointing it at Requesty.
---

# Requesty for Coding Agents

Route any coding agent through Requesty: one key, every model, automatic provider failover, and spend per developer, repo and branch.

## Fastest path: the Requesty CLI

The CLI signs in through the browser, creates a key and writes each agent's config for you (it backs up the old config first).

```bash
curl -fsSL https://raw.githubusercontent.com/requestyai/cli/main/install.sh | sh
requesty            # pick a harness and a model, the CLI writes its config
requesty claude     # or: run a harness on Requesty for one session only
requesty codex
requesty opencode
```

Put CLI flags right after the harness name: `requesty claude --model claude-opus-5-5`, `requesty claude --choose-model`.

Use the manual setups below when the CLI is not an option or the user wants to see what changes.

## Which model ID to use

| Form | Example | Behaviour |
|---|---|---|
| Managed policy (bare name) | `claude-sonnet-5-5`, `gpt-6-sol` | Requesty picks the best provider and fails over. Use by default. |
| `@eu` managed policy | `claude-sonnet-5-5@eu` | Same, but EU-hosted endpoints only. |
| Pinned provider | `anthropic/claude-sonnet-5-5` | One provider, no automatic failover. |
| Your routing policy | `policy/coding-default` | Fallback, load balancing, latency or auto routing you defined. |

List what the key can use: `curl -s https://router.requesty.ai/v1/models -H "Authorization: Bearer $REQUESTY_API_KEY"`. Managed policies: `GET https://router.requesty.ai/v1/models/managed` (no key needed).

## Claude Code

`~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://router.requesty.ai",
    "ANTHROPIC_AUTH_TOKEN": "<REQUESTY_API_KEY>",
    "ANTHROPIC_MODEL": "claude-sonnet-5-5"
  }
}
```

- The base URL has no `/v1`.
- Prefer `ANTHROPIC_MODEL` over the `/model` command; use `claude --model <id>` for a one-off session.
- `ANTHROPIC_SMALL_FAST_MODEL` sets the background model.
- Optional cost-per-branch tagging: `curl -fsSL https://www.requesty.ai/claude/install.sh | bash` (see the `requesty-headers` skill).

## OpenAI Codex

Run `codex`, choose "Use your own API key" and paste the Requesty key (stored in `~/.codex/auth.json`). Then `~/.codex/config.toml`:

```toml
model = "gpt-6-sol"
model_provider = "requesty"
model_supports_reasoning_summaries = false

[model_providers.requesty]
name = "Requesty"
base_url = "https://router.requesty.ai/v1"
http_headers = { "X-Title" = "OpenAI Codex" }
requires_openai_auth = true
```

- Without `requires_openai_auth = true`, Codex sends no key and gets `401`.
- Without `model_supports_reasoning_summaries = false`, Requesty returns `400 Bad Request`.

## Cursor

Settings > Models > API Keys: enable **OpenAI API Key**, paste the Requesty key, enable **Override OpenAI Base URL** = `https://router.requesty.ai/v1` (the `/v1` matters). Then **Add Custom Model** with a Requesty ID such as `claude-sonnet-5-5`. Tab completions always use Cursor's own models.

## OpenCode

Easiest: `/connect` in OpenCode, choose Requesty, paste the key, then `/models`. Manual `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "requesty/policy/coding-default",
  "provider": {
    "requesty": {
      "options": { "baseURL": "https://router.requesty.ai/v1", "apiKey": "{env:REQUESTY_API_KEY}" },
      "models": {
        "policy/coding-default": { "name": "Coding default (policy)" }
      }
    }
  }
}
```

## Kilo Code

VS Code: pick the **Requesty** provider (not Kilo Gateway), paste the key, choose a model. CLI: `export REQUESTY_API_KEY=...` then `kilo models requesty`. Policies go under `provider.requesty.models` in `kilo.json`, exactly like OpenCode.

## OpenClaw

Requesty is a built-in provider: choose it in the onboarding wizard and paste the key. Switch models with `openclaw models set requesty/claude-haiku-5-5`. Policies go in the `models.providers.requesty.models` array in `~/.openclaw/openclaw.json`, as entries with an `id`. Add the entry to the array, keeping any entries already there:

```json
{ "id": "policy/coding-default", "name": "Coding default (policy)" }
```

Then `openclaw models set requesty/policy/coding-default`. `openclaw config set models.providers.requesty.models '[...]' --strict-json` replaces the whole array, so only use it with the complete list.

OpenClaw treats everything after `@` as an auth profile, so `@eu` IDs lose their suffix. Put EU models in a routing policy and reference `requesty/policy/<name>` instead, and set `models.providers.requesty.baseUrl` to `https://router.eu.requesty.ai/v1/`.

## Hermes Agent

```bash
hermes plugins install requesty --enable
hermes model                                   # choose Requesty, then a model
hermes --provider requesty -m policy/coding-default
```

## Cline / Roo Code

Choose the Requesty provider in the extension settings and paste the key, or use an OpenAI-compatible provider with base URL `https://router.requesty.ai/v1`.

## The policy declaration gotcha

OpenCode, Kilo Code and OpenClaw only know the models in their built-in Requesty catalog. A `policy/...` model (or any model missing from their list) fails with `Model not found` or `Unexpected server error` until it is declared under the provider's `models` block (an object keyed by ID in OpenCode and Kilo, an array of `{ "id": ... }` entries in OpenClaw). The ID is exactly as `GET /v1/models` returns it, without the `requesty/` prefix. Reference it as `requesty/policy/<name>`.

Recommend a routing policy for teams: the model behind it can be changed in the Requesty console without editing anyone's config.

## EU

Swap the host for `router.eu.requesty.ai` (Claude Code: `https://router.eu.requesty.ai`; OpenAI-style clients: `https://router.eu.requesty.ai/v1`) and use `@eu` models. See the `requesty-eu-data-residency` skill.

## Verify

Send one prompt, then open https://app.requesty.ai/logs. The request should appear within seconds with model, cost and tokens. If it fails, see the `requesty-troubleshooting` skill.

## Links

- Integration guides: https://docs.requesty.ai/integrations/claude-code (and sibling pages)
- Requesty CLI: https://docs.requesty.ai/integrations/requesty-cli
- Managed policies: https://docs.requesty.ai/features/managed-policies
