---
name: plurel-pay-integrate
description: Integrate Plurel Pay split checkout into a merchant app. Use when adding Plurel Pay, creating sessions, signing carts, handling webhooks, or wiring @plurel/sdk or REST /api/v1.
---

# Integrate Plurel Pay

Product name is **Plurel Pay**. Public docs: https://plurelpay.com/docs

Prefer the plugin MCP (`plurel-pay-mcp` skill) for sandbox verification. App code should call REST or `@plurel/sdk`, not embed MCP in the merchant runtime.

## Credentials

| Kind | Prefix | Use |
|------|--------|-----|
| Publishable | `plurel_pk_test_` / `plurel_pk_live_` | Read + signed session create |
| Secret | `plurel_sk_test_` / `plurel_sk_live_` | Write sessions and webhooks. Keep server-side. |
| Signing | `plurel_sign_…` | HMAC cart on the merchant server. Never send to MCP or the browser. |

Store secrets in env / Worker secrets. Never commit them.

## Checkout path

1. Build a cart (`total` integer minor units, `currency`, `items`).
2. Sign the cart server-side (`@plurel/sdk` or `POST /api/cart/sign`).
3. Create a session (`POST /api/v1/sessions` or MCP `sessions.create` in sandbox).
4. Redirect the buyer to the returned `session_url`.
5. Confirm settlement on webhooks, not only the success URL.

Amounts are integer minor units. Do not send decimal currency strings.

## Webhooks

Register a HTTPS endpoint. Verify the webhook signature from `PLUREL_WEBHOOK_SECRET`. MCP `webhooks.register` requires that secret as input and never echoes it.

## Live vs sandbox

Default to sandbox keys. Live mutations through MCP need an explicit `confirm_live: true` and a user request. Do not flip a merchant to live as a side effect of agent setup.
