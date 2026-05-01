# Secrets register

This file tracks **which** credentials exist for the UpCircle stack and **what env var name** each binds to. It does **not** store the real values — those live in:

- `Secrets.local.md` (gitignored, kept on Will's machine)
- A password manager (1Password / Bitwarden — recommended source of truth)

When a credential is mentioned in conversation, Claude should add or update the matching row here and write the real value to `Secrets.local.md`.

---

## Shape

Every row should describe:

- **Service** — short name matching `Tools.md`
- **Auth kind** — `api-key`, `bearer`, `oauth`, `client_credentials`, `cookie`
- **Env vars** — the variable names the value is read from
- **Rotation** — does the value expire? How often?
- **Where the real value lives** — `Secrets.local.md` / 1Password / browser-captured-each-time

---

## Register

| Service | Auth | Env vars | Rotation | Real value location |
|---|---|---|---|---|
| Shopify (UK) | api-key | `SHOPIFY_UK_DOMAIN`, `SHOPIFY_UK_ACCESS_TOKEN` | manual | 1Password |
| Shopify (US) | api-key | `SHOPIFY_US_DOMAIN`, `SHOPIFY_US_ACCESS_TOKEN` | manual | 1Password |
| Shopify (EU) | api-key | `SHOPIFY_EU_DOMAIN`, `SHOPIFY_EU_ACCESS_TOKEN` | manual | 1Password |
| Xero (UK) | client_credentials | `XERO_UK_CLIENT_ID`, `XERO_UK_CLIENT_SECRET`, `XERO_UK_TENANT_ID` | renew in Xero UI | 1Password |
| Xero (US) | client_credentials | `XERO_US_CLIENT_ID`, `XERO_US_CLIENT_SECRET`, `XERO_US_TENANT_ID` | renew in Xero UI | 1Password |
| Xero (EU) | client_credentials | `XERO_EU_CLIENT_ID`, `XERO_EU_CLIENT_SECRET`, `XERO_EU_TENANT_ID` | renew in Xero UI | 1Password (tenant_id pending) |
| Meta Ads | oauth (system user) | `META_SYSTEM_USER_TOKEN`, `META_VERIFY_TOKEN` | long-lived | 1Password |
| Klaviyo | api-key | `KLAVIYO_API_KEY` | manual | TODO |
| Joiin | bearer | `JOIIN_API_KEY` | manual | 1Password |
| Skio | api-key | `SKIO_API_KEY` | manual | 1Password |
| Junip | api-key | `JUNIP_API_KEY`, `JUNIP_SECRET_KEY` | manual | 1Password |
| Triple Whale | api-key | `TRIPLE_WHALE_API_KEY` | manual | 1Password |
| Metricool | api-key | `METRICOOL_API_KEY`, `METRICOOL_USER_ID`, `METRICOOL_BLOG_ID` | manual | 1Password |
| Convert.com | api-key | `CONVERT_API_KEY`, `CONVERT_API_SECRET` | manual | 1Password |
| Octolens | api-key | `OCTOLENS_API_KEY` | manual | 1Password |
| Writesonic | bearer (JWT) | `WRITESONIC_TOKEN`, `WRITESONIC_PROJECT_ID` | ~30 days | 1Password (re-capture from cookie) |
| RetentionX | bearer (JWT) | `RETENTIONX_TOKEN`, `RETENTIONX_COMPANY_ID` | 24 hours | re-capture per session |
| Slack | cookie | `SLACK_MCP_XOXC_TOKEN`, `SLACK_MCP_XOXD_TOKEN` | when broken | re-capture from browser |
| GitHub | api-token | `GITHUB_TOKEN` | per-token expiry | 1Password |
| Google Workspace | oauth | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | manual | TODO |
| Outlook / MS365 | oauth | `MS365_CLIENT_ID`, `MS365_CLIENT_SECRET`, `MS365_REFRESH_TOKEN` | per refresh token | TODO (planned) |
| Amazon Vendor | oauth | `AMAZON_VENDOR_LWA_CLIENT_ID`, `AMAZON_VENDOR_LWA_CLIENT_SECRET`, `AMAZON_VENDOR_REFRESH_TOKEN` | per refresh token | TODO |
| TikTok Shop | oauth | `TIKTOK_SHOP_APP_KEY`, `TIKTOK_SHOP_APP_SECRET`, `TIKTOK_SHOP_ACCESS_TOKEN` | per refresh token | TODO |
| Meta Commerce | oauth | `META_COMMERCE_ACCESS_TOKEN`, `META_COMMERCE_CATALOG_ID`, `META_COMMERCE_PAGE_ID` | long-lived once issued | TODO (App Review pending) |
