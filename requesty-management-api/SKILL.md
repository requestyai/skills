---
name: requesty-management-api
description: Automate Requesty administration with the Management API at api-v2.requesty.ai, covering API keys (create, limits, labels, expiry, usage), groups and budgets, members, service accounts, access lists, organization approved models, routing policies, usage and the audit log. Use this skill when the user wants to script Requesty setup, provision or rotate API keys, give each customer or CI run its own key, set spend limits programmatically, offboard a member, restrict models for a team, create a routing policy from code, or export usage.
---

# Requesty Management API

Base URL: `https://api-v2.requesty.ai/v1/manage`. Authenticate with an admin API key (an API key with manage permissions) as a bearer token. Available on every plan.

```bash
export REQUESTY_MANAGEMENT_KEY=...   # admin key, keep it out of code and logs
curl -s https://api-v2.requesty.ai/v1/manage/org -H "Authorization: Bearer $REQUESTY_MANAGEMENT_KEY"
```

OpenAPI spec: https://docs.requesty.ai/api-reference/requesty_management-openapi.json. Read it for exact request and response fields before calling an endpoint you have not used.

## Endpoints

| Area | Endpoints |
|---|---|
| API keys | `GET/POST /apikey`, `GET/DELETE /apikey/{id}`, `GET /apikey/{id}/usage`, `POST /apikey/{id}/limit`, `/label`, `/expiry` |
| Groups | `GET/POST /group`, `GET/DELETE /group/{id}`, `PATCH /group/{id}/budget`, `/budget-per-user`, `/label` |
| Group members | `POST/DELETE /group/{id}/member`, `PUT /group/{group_id}/member/{member_id}/role`, `/budget-override` |
| Organization | `GET /org`, `GET /org/usage`, `GET /org/audit-log`, `GET /org/member`, `DELETE /org/member/{user_id}` |
| Service accounts | `GET /service-account` |
| Access lists | `GET/POST /access-list`, `GET/PATCH/DELETE /access-list/{id}`, `PUT/DELETE /group/{group_id}/access-list/{access_list_id}`, `POST /org/group/access-list` (group default) |
| Approved models | `GET/POST /org/approved-model` |
| Routing policies | `GET/POST /policy`, `PATCH/DELETE /policy/{policy_id}` |

## Recipes

### Short-lived key for a CI run or customer

```bash
# Capture the new key instead of printing it, so it never appears in CI logs.
RESPONSE=$(curl -s -X POST https://api-v2.requesty.ai/v1/manage/apikey \
  -H "Authorization: Bearer $REQUESTY_MANAGEMENT_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "ci-run-1234",
    "service_account_id": "<id from GET /service-account>",
    "monthly_limit": 5,
    "expires_at": "2026-12-31T23:59:59Z"
  }')
export KEY_ID=$(echo "$RESPONSE" | jq -r .api_key_id)
export REQUESTY_API_KEY=$(echo "$RESPONSE" | jq -r .api_key)
echo "::add-mask::$REQUESTY_API_KEY"   # GitHub Actions; use your CI's secret masking
```

Service accounts are non-human owners for keys, so spend is not tied to a person. Create them in the console (Admin Panel > Service Accounts); the API lists them. Delete the key at the end of the run with `DELETE /apikey/{id}`.

### Budgets

- Key: `POST /apikey/{id}/limit` sets the monthly spend limit. Hitting it returns `412` on inference.
- Group: `PATCH /group/{id}/budget` and `/budget-per-user`. `0` means unlimited. Responses return `monthly_budget` and `monthly_budget_per_user`; `monthly_limit` on groups is deprecated.

### Restrict models

Resolution order, most specific non-empty layer wins: **API key access list > group access list > group default access list > organization approved models**. If approved models are not configured, every model is allowed.

- Update calls **set** the full model list, they do not add. Read the list, edit it, send every modality back.
- Lists apply to all modalities. A list with only chat models blocks embeddings, images, audio and decision models.
- `GET https://router.requesty.ai/v1/models` with the restricted key shows exactly what it can call. Coding tools read the same list.

### Routing policy from code

`POST /policy` creates fallback, load balancing, latency and auto (decision) policies. Example auto policy:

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

Check the Create Policy schema for the fallback, load balancing and latency config shapes.

### Offboarding

`DELETE /org/member/{user_id}` revokes the member's access and invalidates their API keys. Check `GET /org/audit-log` afterwards.

### Usage

`GET /apikey/{id}/usage` per key, `GET /org/usage` for the organization. For full exports and dashboards see the `requesty-observability` skill.

## Safety

- Confirm with the user before deleting keys, members, groups, lists or policies, and before replacing an access list or approved models list.
- Never print the management key or newly created API keys in logs or commit them.

## Links

- Overview: https://docs.requesty.ai/api-reference/management-apis
- Access lists: https://docs.requesty.ai/features/access-lists
- Approved models: https://docs.requesty.ai/features/approved-models
- Groups: https://docs.requesty.ai/features/groups
- Service accounts: https://docs.requesty.ai/features/service-accounts
