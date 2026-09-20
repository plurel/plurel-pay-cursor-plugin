# Plurel Pay for Cursor

Cursor plugin for [Plurel Pay](https://plurelpay.com): a remote merchant MCP server plus skills, rules, and commands for sandbox-first split checkout.

## What it includes

- **MCP** at `https://plurelpay.com/mcp` (Streamable HTTP on the Plurel Pay Worker)
- **Skills** for MCP tool use and merchant integration
- **Rules** so agents stay on sandbox keys and never leak signing secrets
- **Commands** to verify credentials and create a sandbox session

## Install

### Cursor Marketplace

Search **Plurel Pay** in Cursor Settings → Plugins, or install from this repository once listed.

### Local

1. Copy this folder to `~/.cursor/plugins/local/plurel-pay`
2. Reload Cursor
3. Open Plugins → Configure and set `PLUREL_SECRET_KEY` to a sandbox secret (`plurel_sk_test_…`) from [Developers](https://plurelpay.com/merchants/integration#api-keys)

## Configure

The plugin declares `PLUREL_SECRET_KEY`. Cursor substitutes it into the MCP `Authorization` header. Do not put signing secrets (`plurel_sign_…`) or webhook secrets in that field.

## MCP tools

| Tool | Mutating | Purpose |
|------|----------|---------|
| `docs.search` / `docs.get` | no | Curated integration docs |
| `credentials.verify` | no | Key prefix, merchant, scopes |
| `cart.sign_guidance` | no | How to HMAC without pasting a signing secret |
| `sessions.create` | yes | Sandbox-first checkout session |
| `sessions.get` / `sessions.cancel` | get no / cancel yes | Inspect or cancel |
| `webhooks.list` / `webhooks.register` | register yes | Endpoints; secret never returned |

Docs: https://plurelpay.com/docs/mcp

## Safety

- Prefer `plurel_sk_test_…`
- Live mutations require `confirm_live: true`
- MCP never returns signing secrets, raw API keys, or organizer `access=` URLs

## License

MIT
