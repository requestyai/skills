# Requesty agent skills

Skills that teach AI agents to use [Requesty](https://www.requesty.ai), the LLM gateway for 600+ models.

Install all of them with the [skills](https://skills.sh) CLI:

```bash
npx skills add requestyai/skills
```

| Skill | What it does |
|---|---|
| [`requesty-headers`](claude-code-analytics/skills/requesty-headers) | Configures Claude Code to automatically attach branch, repo, agent, and user headers to every API request when routing through Requesty's gateway. |
| [`requesty-opencode-analytics`](opencode-analytics) | Installs a shell wrapper and configures OpenCode to send per-session metadata headers (branch, repo, agent, user) to Requesty's gateway. |
| [`requesty-advanced-routing`](requesty-advanced-routing) | Set up Requesty Advanced Routing policies, which rank the models in a policy on every request by a weighted mix of speed, price and reliability from live performance data, then fall back down the ranking on failure. |
| [`requesty-api-integration`](requesty-api-integration) | Comprehensive guide for AI agents to integrate with the Requesty API gateway. |
| [`requesty-auto-routing`](requesty-auto-routing) | Set up Requesty Auto Routing (beta), where a decision model reads the first message of each conversation and sends it to the right model, so easy requests go to a fast cheap model and hard ones to the strongest. |
| [`requesty-byok`](requesty-byok) | Use your own provider API keys (BYOK) with Requesty for OpenAI, Anthropic, Amazon Bedrock, Azure AI Foundry, Google AI Studio, Vertex AI, Mistral and xAI, including regional endpoints and mixing your keys with Requesty capacity in fallback policies. |
| [`requesty-coding-agents`](requesty-coding-agents) | Point AI coding agents at Requesty so they get 600+ models, failover and cost tracking through one API key. |
| [`requesty-cost-optimization`](requesty-cost-optimization) | Reduce AI costs by up to 90% with Requesty's caching, budget controls, and cost tracking. |
| [`requesty-eu-data-residency`](requesty-eu-data-residency) | Keep AI requests inside the EU with Requesty, covering both Requesty's own processing (the Frankfurt router.eu.requesty.ai endpoint) and model inference (@eu managed policies and EU-region model IDs), plus organization-wide enforcement, EU-only fallback policies and coding agent setup. |
| [`requesty-framework-integrations`](requesty-framework-integrations) | Integrate Requesty's unified AI gateway with popular frameworks: OpenAI SDK, Anthropic SDK, LangChain, PydanticAI, Vercel AI SDK, LlamaIndex, Haystack, and direct HTTP. |
| [`requesty-guardrails`](requesty-guardrails) | Configure enterprise-grade security filters for AI requests: PII detection, secret key scanning, and financial data masking through Requesty's guardrails. |
| [`requesty-management-api`](requesty-management-api) | Automate Requesty administration with the Management API at api-v2.requesty.ai, covering API keys (create, limits, labels, expiry, usage), groups and budgets, members, service accounts, access lists, organization approved models, routing policies, usage and the audit log. |
| [`requesty-mcp-gateway`](requesty-mcp-gateway) | Set up and manage MCP (Model Context Protocol) servers through Requesty's unified gateway. |
| [`requesty-migration`](requesty-migration) | Migrate an application or coding agent to Requesty from OpenRouter, LiteLLM, a self-hosted proxy, or direct OpenAI/Anthropic/Bedrock/Azure calls. |
| [`requesty-model-discovery`](requesty-model-discovery) | Discover, search, compare, and select from 600+ AI models available through Requesty's unified gateway. |
| [`requesty-observability`](requesty-observability) | Set up full-stack LLM observability with Requesty: usage analytics, cost tracking, performance monitoring, session reconstruction, and tool call analytics. |
| [`requesty-routing-policies`](requesty-routing-policies) | Build intelligent routing policies for LLM requests: fallback chains, load balancing, and latency-based routing through Requesty's gateway. |
| [`requesty-troubleshooting`](requesty-troubleshooting) | Diagnose and fix failed Requesty requests by mapping HTTP status codes and error messages (401, 402, 403, 404, 412, 413, 422, 424, 429, 499, 5xx, 529, context length and guardrail errors) to their cause and fix, and decide whether to retry, fail over or change the request. |

Docs: https://docs.requesty.ai
