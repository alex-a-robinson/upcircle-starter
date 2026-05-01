# Tools registry

Catalogue of every external tool, integration and API used in the UpCircle stack. Claude maintains this file automatically — see the auto-tracking section in `CLAUDE.md`.

**Conventions**

- One row per service, sorted alphabetically inside each section.
- `Status` is one of: `live` (working), `placeholder` (creds missing), `planned` (not connected yet).
- `Auth` is one of: `api-key`, `bearer`, `oauth`, `client_credentials`, `cookie`.
- `Env vars` lists the variable names a script or MCP would expect. Real values live in `Secrets.md` (or the local-only `Secrets.local.md`).

---

## Commerce + storefront

| Service | Used for | Auth | Env vars | Status |
|---|---|---|---|---|
| Shopify (UK) | Primary UK storefront, orders, products, payouts | api-key | `SHOPIFY_UK_DOMAIN`, `SHOPIFY_UK_ACCESS_TOKEN` | live |
| Shopify (US) | US storefront | api-key | `SHOPIFY_US_DOMAIN`, `SHOPIFY_US_ACCESS_TOKEN` | live |
| Shopify (EU) | EU / Ireland storefront | api-key | `SHOPIFY_EU_DOMAIN`, `SHOPIFY_EU_ACCESS_TOKEN` | live |
| Amazon Vendor | Amazon B2B / vendor central | oauth | `AMAZON_VENDOR_LWA_CLIENT_ID`, `AMAZON_VENDOR_LWA_CLIENT_SECRET`, `AMAZON_VENDOR_REFRESH_TOKEN` | placeholder |
| TikTok Shop | TikTok marketplace | oauth | `TIKTOK_SHOP_APP_KEY`, `TIKTOK_SHOP_APP_SECRET`, `TIKTOK_SHOP_ACCESS_TOKEN` | placeholder |

## Finance

| Service | Used for | Auth | Env vars | Status |
|---|---|---|---|---|
| Xero (UK) | UK ledger (Optiat Ltd) | client_credentials | `XERO_UK_CLIENT_ID`, `XERO_UK_CLIENT_SECRET`, `XERO_UK_TENANT_ID` | live |
| Xero (US) | US ledger | client_credentials | `XERO_US_CLIENT_ID`, `XERO_US_CLIENT_SECRET`, `XERO_US_TENANT_ID` | live |
| Xero (EU) | EU / Ireland ledger | client_credentials | `XERO_EU_CLIENT_ID`, `XERO_EU_CLIENT_SECRET`, `XERO_EU_TENANT_ID` | placeholder (tenant_id pending) |
| Joiin | Multi-entity consolidation reports | bearer | `JOIIN_API_KEY` | live |

## Marketing + ads

| Service | Used for | Auth | Env vars | Status |
|---|---|---|---|---|
| Meta Ads | Paid social spend, MER, ROAS | oauth | `META_SYSTEM_USER_TOKEN`, `META_VERIFY_TOKEN` | live |
| Meta Commerce | Catalogue / shop on Meta | oauth | `META_COMMERCE_ACCESS_TOKEN`, `META_COMMERCE_CATALOG_ID`, `META_COMMERCE_PAGE_ID` | placeholder (App Review pending) |
| Klaviyo | Email + SMS retention | api-key | `KLAVIYO_API_KEY` | placeholder |
| Triple Whale | Marketing analytics, blended ROAS | api-key | `TRIPLE_WHALE_API_KEY` | live |
| Metricool | Social scheduling + analytics | api-key | `METRICOOL_API_KEY`, `METRICOOL_USER_ID`, `METRICOOL_BLOG_ID` | live |
| Convert.com | A/B testing on Shopify | api-key | `CONVERT_API_KEY`, `CONVERT_API_SECRET` | live |

## Retention + reviews

| Service | Used for | Auth | Env vars | Status |
|---|---|---|---|---|
| Skio | Subscriptions on Shopify | api-key | `SKIO_API_KEY` | live |
| Junip | Product reviews | api-key | `JUNIP_API_KEY`, `JUNIP_SECRET_KEY` | live |
| RetentionX | Cohort + LTV analytics | bearer (short-lived JWT) | `RETENTIONX_TOKEN`, `RETENTIONX_COMPANY_ID` | placeholder (re-capture per session) |

## SEO / brand monitoring

| Service | Used for | Auth | Env vars | Status |
|---|---|---|---|---|
| Octolens | Brand + competitor mention monitoring | api-key | `OCTOLENS_API_KEY` | live |
| Writesonic | AI visibility / GEO dashboards | bearer (rotating JWT) | `WRITESONIC_TOKEN`, `WRITESONIC_PROJECT_ID` | live (rotates ~30 days) |

## Productivity / collaboration

| Service | Used for | Auth | Env vars | Status |
|---|---|---|---|---|
| Slack | Internal comms, queue posts | cookie | `SLACK_MCP_XOXC_TOKEN`, `SLACK_MCP_XOXD_TOKEN` | live (rotate when broken) |
| Google Workspace | Drive, Docs | oauth | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | placeholder |
| Outlook / Microsoft 365 | Will's primary email + calendar | oauth | `MS365_CLIENT_ID`, `MS365_CLIENT_SECRET`, `MS365_REFRESH_TOKEN` | planned |
| GitHub | Theme + automation repos | api-token | `GITHUB_TOKEN` | live |

---

## Adding a new tool

When a tool is mentioned, Claude should:

1. Search this file for the service name.
2. If absent, add a row in the right section with placeholder env vars and `placeholder` status.
3. Add a matching entry in `Secrets.md` describing the auth shape (no real values).
4. Tell the user in one line what was added.

If the tool is mentioned with credential values, Claude should:

1. Add the row here with `live` status.
2. Add the placeholders to `Secrets.md`.
3. Write the real values to `Secrets.local.md` (gitignored).
