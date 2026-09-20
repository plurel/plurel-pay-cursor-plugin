---
name: create-sandbox-session
description: Create a sandbox Plurel Pay checkout session through MCP
---

1. Call `credentials.verify`. Stop if the key is missing, invalid, or live without the user asking for live.
2. If a cart signature is required, call `cart.sign_guidance` and use the merchant signing path. Do not ask for `plurel_sign_…`.
3. Call `sessions.create` with a small sandbox cart (integer minor units). Do not set `confirm_live`.
4. Return `session_id`, `session_url`, and `expires_at` only.
