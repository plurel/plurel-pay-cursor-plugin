---
name: plurel-pay-mcp
description: Operate the Plurel Pay remote MCP server for merchant sandbox integration. Use when connecting Cursor to Plurel Pay, verifying API keys, searching docs, creating or inspecting checkout sessions, canceling sessions, or registering webhooks through MCP tools.
---

# Plurel Pay MCP

Remote Streamable HTTP MCP on the plurelpay-web Worker.

- Endpoint: `https://plurelpay.com/mcp`
- Auth: `Authorization: Bearer <merchant API key>`
- Preferred key: sandbox secret `plurel_sk_test_…` (payments:write + webhooks)
- Docs: https://plurelpay.com/docs/mcp

Configure the plugin variable `PLUREL_SECRET_KEY` in Cursor (Plugins → Configure). Never put signing secrets (`plurel_sign_…`) or webhook secrets in that field.

## Tool order

1. `credentials.verify` — merchant id/name, key kind, environment, scopes, key prefix only.
2. `docs.search` / `docs.get` — slugs: `getting-started`, `credentials`, `cart-signing`, `api`, `webhooks`, `security`, `mcp`.
3. `cart.sign_guidance` — how to HMAC via `@plurel/sdk` or `/api/cart/sign`. Does not sign.
4. `sessions.create` — sandbox-first. Needs `payments:write`. Cart + optional `signature` (or headless). Live keys need `confirm_live: true`.
5. `sessions.get` / `sessions.cancel` — by `session_id`.
6. `webhooks.list` / `webhooks.register` — environment follows merchant sandbox mode. Caller supplies `secret`; MCP never returns it.

## Safety

- Tool results are JSON `{ ok, data }` or `{ ok: false, error, message }`.
- `sessions.create` returns a non-privileged `session_url` and opaque `session_id` only. Do not reconstruct `access=` organizer links.
- `credentials.verify` returns a key prefix only.
- Live mutating tools stay blocked unless `confirm_live: true`.
- Do not invent API keys, signing secrets, or webhook secrets.

## First dry-run

`credentials.verify` → `sessions.create` (sandbox cart) → `sessions.get`.
