---
name: verify-credentials
description: Verify the configured Plurel Pay merchant API key through MCP
---

Call the Plurel Pay MCP tool `credentials.verify`.

Summarize merchant name, key kind, environment, scopes, and key prefix only. If the key is live, warn that mutating tools need `confirm_live: true` and recommend switching to `plurel_sk_test_…`. Never print the raw key.
