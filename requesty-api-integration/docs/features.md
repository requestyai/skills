# Requesty Features

## Intelligent Routing

Route requests across 40+ providers through one API endpoint.

- **Fallback policies**: Automatic failover chains. If model A fails, try model B, then C.
- **Load balancing**: Weighted traffic distribution across models.
- **Latency routing**: Automatically picks the fastest available model.
- **Auto routing**: A decision model reads the first message and picks the model for the conversation.

Create policies at https://app.requesty.ai/routing-policies.
Use `model="policy/your-policy-name"` in requests.

## Prompt Caching

Automatic prompt caching reduces input token costs by up to 90% on supported models.

```python
response = client.chat.completions.create(
    model="anthropic/claude-sonnet-5-5",
    messages=messages,
    extra_body={"requesty": {"auto_cache": True}}
)
```

Requesty adds the provider's prompt-cache markers for you. Repeated requests with the same long prefix (system prompt, documents, history) are billed at the cached input price.

## Observability

Real-time dashboards at https://app.requesty.ai/analytics:

- Cost per model, user, team, API key
- Latency percentiles (P50/P90/P95/P99)
- Error rates and status code distribution
- Token usage and cache savings
- Tool call analytics

### Custom analytics headers

Tag requests with metadata for filtering:

```python
response = client.chat.completions.create(
    model="openai/gpt-6-sol",
    messages=messages,
    extra_headers={
        "X-Requesty-Branch": "feat/new-feature",
        "X-Requesty-User": "alice",
        "X-Requesty-Team": "platform"
    }
)
```

## Enterprise Governance

- **RBAC**: Role-based access control across all features
- **Approved models**: Organization-level model whitelists
- **Access lists**: Per-key or per-group model restrictions
- **Spend limits**: Budget caps per API key, group, or user
- **Guardrails**: PII detection, prompt injection blocking, content filtering
- **Audit logs**: Full request/response logging with session reconstruction

## MCP Gateway

Connect AI coding tools to MCP servers through Requesty:

- Unified gateway for Claude Code, Cursor, Roo Code
- Per-user API key management for MCP access
- Usage analytics for MCP servers
- Server management dashboard

Docs: https://docs.requesty.ai/features/mcp-gateway

## Supported Capabilities

| Feature | Endpoint | Notes |
|---------|----------|-------|
| Chat completions | POST /v1/chat/completions | OpenAI-compatible |
| Responses API | POST /v1/responses | OpenAI Responses format |
| Messages API | POST /v1/messages | Anthropic-compatible |
| Streaming | All inference endpoints | SSE format |
| Function calling | Chat completions | Tool use support |
| Structured outputs | Chat completions | JSON schema enforcement |
| Embeddings | POST /v1/embeddings | Multiple providers |
| Image generation | POST /v1/images/generations | DALL-E, Stable Diffusion |
| Image editing | POST /v1/images/edits | Inpainting support |
| Text to speech | POST /v1/audio/speech | Multiple voices |
| Transcription | POST /v1/audio/transcriptions | Whisper-compatible |
| Vision | Chat completions | Image input support |
| PDF support | Chat completions | Document analysis |
| Web search | Chat completions | Real-time information |
| Reasoning | Chat completions | Extended thinking tokens |

## Data Privacy

- **Zero Data Retention (ZDR)**: Organization-level guarantee that prompts and responses are never stored
- **EU routing**: Frankfurt-based endpoints for GDPR compliance
- **SOC 2 and GDPR**: Requesty is SOC 2 Type I certified (Type II audit in progress) and GDPR compliant, with a DPA available. Details: https://trust.requesty.ai
- **Compliance evidence**: Downloadable report from the Compliance page
- **BYOK**: Your provider keys, your data policies
