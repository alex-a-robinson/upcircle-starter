# Workflow: monthly close

Repeatable process for closing the books across all three regions and producing the consolidated group P&L in GBP.

## Inputs

- Xero UK / US / EU — all three connected (`Tools.md`)
- Joiin — for the consolidation step
- Shopify payouts (3) — for sales reconciliation
- Meta Ads spend by region

## Steps

1. <!-- TODO: confirm bank feeds reconciled in each Xero -->
2. <!-- TODO: pull P&L per region via Xero API -->
3. <!-- TODO: FX-translate US + EU to GBP at month-end rate -->
4. <!-- TODO: run Joiin consolidation report -->
5. <!-- TODO: produce variance vs budget -->
6. <!-- TODO: write narrative -->

## Output

`Projects/monthly-close/<YYYY-MM>.md` — full pack.

## Cadence

Run by working day 5 of the following month.
