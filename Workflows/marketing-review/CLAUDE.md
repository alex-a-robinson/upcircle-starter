# Workflow: weekly marketing review

Pulls spend / revenue / efficiency across UK, US and EU and lands a one-page weekly readout.

## Inputs

- Meta Ads (`META_SYSTEM_USER_TOKEN`) — spend by ad account
- Shopify (3) — revenue, new vs returning split
- Triple Whale (`TRIPLE_WHALE_API_KEY`) — blended ROAS / nCAC if available
- Klaviyo — email-attributed revenue (when wired)

## Steps

1. <!-- TODO: pull last-7-days spend per region -->
2. <!-- TODO: pull last-7-days revenue per region -->
3. <!-- TODO: compute MER = revenue / spend per region + group -->
4. <!-- TODO: flag any region where MER < target (default 3x) -->
5. <!-- TODO: write the readout into `Templates/weekly-update.md` -->

## Output

Posted in Slack `#ai-automation` and saved to `Projects/marketing-review/<YYYY-WW>.md`.

## Cadence

Every Monday morning.
