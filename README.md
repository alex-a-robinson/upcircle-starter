# UpCircle starter

A Claude Code operating system for running a multi-region DTC skincare brand. Built for [UpCircle Beauty](https://upcirclebeauty.com), shared as a public starter so other small DTC ops teams can fork it.

Adapted from [Carl Vellotti's Personal Operating System](https://github.com/carlvellotti/carls-product-os).

## What's in here

```
upcircle-os/
├── CLAUDE.md             ← Entry point — Claude reads this first
├── GOALS.md              ← Identity, ownership, current goals
├── Tasks/                ← active.md / backlog.md / archive
├── Projects/             ← Bigger initiatives
├── Workflows/            ← Repeatable processes (monthly close, marketing review)
├── Meetings/             ← 1on1s, standups, suppliers, one-offs
├── Knowledge/            ← Reference, People, Research, Brand
├── Templates/            ← Document skeletons
├── Tools/                ← Scripts and utilities
├── _Registry/
│   ├── Tools.md          ← Catalogue of integrations and APIs
│   ├── Secrets.md        ← Which credentials exist (no values)
│   ├── MCPs.md           ← Connected MCP servers
│   └── Tags.md
└── _temp/
```

## Why this shape

DTC brands at this size run on the same handful of platforms — Shopify, Xero, Klaviyo, Meta Ads, a 3PL or two — across multiple legal entities. The interesting work is **gluing them together**: consolidated finance, marketing efficiency, retention cohorts, supply visibility. This OS gives Claude a stable place to put its knowledge of those platforms, the tools to talk to them, and the workflows that combine them.

## How to use this

1. **Fork or clone** this repo into your local Claude Code workspace.
2. **Edit `CLAUDE.md` and `GOALS.md`** to match your business.
3. **Fill in `_Registry/Tools.md`** with the integrations you actually use.
4. **Add real credential values to `_Registry/Secrets.local.md`** (gitignored). Never commit real values.
5. **Start small** — copy a template, run a workflow, iterate.

## Auto-tracking behaviour

`CLAUDE.md` instructs Claude to maintain `_Registry/Tools.md` automatically: any time a tool, integration, or API is mentioned, Claude adds it to the registry (or updates the existing row), with placeholder env vars and status. Real credential values never leave `Secrets.local.md`. The aim is that the registry is always current without anyone having to remember to update it.

## Credit

Original structure and concepts: [Carl Vellotti](https://github.com/carlvellotti) — see [Carl's Product OS](https://github.com/carlvellotti/carls-product-os).
