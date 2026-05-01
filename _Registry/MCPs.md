# MCPs

Model Context Protocol servers configured for this workspace. Skeleton — fill in as we wire each one up.

---

## Active

<!-- TODO: list each MCP with capabilities, common uses, env vars -->

### Octolens

- **Server:** `octolens`
- **Endpoint:** `https://app.octolens.com/api/mcp?token=$OCTOLENS_API_KEY`
- **Tools:** `list_mentions`, `analytics`
- **Used for:** brand + competitor mention monitoring

### Slack

- **Server:** `slack`
- **Used for:** UpCircle workspace — read messages, post to channels (`#ai-automation`, etc.)
- **Auth:** browser cookies (`xoxc` + `xoxd`)

---

## Planned

| Server | Purpose |
|---|---|
| `shopify` | Native Shopify MCP for orders / products |
| `xero` | Multi-tenant Xero queries |
| `klaviyo` | Klaviyo segments + campaign metadata |
| `ms365` | Outlook + Calendar |

---

## Configuration

MCPs are configured in Claude Code settings or `.mcp.json` at the project root. Each server should pull credentials from env vars listed in `Tools.md`, never hard-coded.
