# CLAUDE.md

Entry point for Claude Code working in an UpCircle team member's operating system. Read this first.

## Who I Am

<!-- Claude: when this file is first opened, ask the team member their name, role and team, and fill this section in. -->

**Name:** TODO
**Role:** TODO
**Team:** TODO
**Started at UpCircle:** TODO

## About UpCircle

UpCircle Beauty is a multi-region DTC skincare brand built on a circular-economy idea: take by-product ingredients that would otherwise go to landfill (used coffee grounds, fruit stones, argan shells, olive stones, by-product fruit waters) and turn them into skincare, haircare and bodycare products.

- **Founded:** 2016 by siblings **Anna Brightman** and **William Brightman**, after Will asked his local London coffee shop what happened to their used grounds and learned the cafe paid the council to send them to landfill.
- **Original concept:** coffee body scrub, tested at the London Coffee Festival.
- **Rebrand:** launched as UpCircle in August 2018 to emphasise the circular-economy mission.
- **B Corp** certified. All products are vegan, cruelty-free, and packaged with recyclability + a refill scheme in mind.
- **Range:** skincare (cleansers, serums, moisturisers, eye cream, face oils, SPF, masks), haircare (shampoo, conditioner, scalp oil), bodycare (hand cream, body wash, deodorant), plus accessories and perfumes.
- **By-product ingredients:** ten so far across coffee, chai, argan shells, olive stones, apricot stones, fruit waters from juicing, bark extracts from the wood industry, and others.
- **Channels:** DTC via Shopify (UK, US, EU), plus retail (Boots, Sainsbury's, Holland & Barrett, Whole Foods, JCPenney, Credo, Selfridges) and marketplaces (Ocado, Feel Unique, Amazon).
- **Reach:** stocked in 40+ countries. Coffee grounds collected from 100+ artisan coffee houses across London.
- **Investment:** Dragons' Den deal, August 2018.

## What This System Is

A workspace where you run your part of UpCircle with Claude as a thinking partner. It holds:

1. Goals, what you own, who the stakeholders are
2. Active tasks and longer-running projects
3. Repeatable workflows (monthly close, weekly marketing review, supplier reviews, CS triage…)
4. Meeting notes
5. Reference knowledge about UpCircle and your patch of it
6. The tools, MCPs and secrets that make integrations work

## Folder Structure

```
upcircle-os/
├── CLAUDE.md             ← You are here
├── GOALS.md              ← Identity, ownership, current goals
├── Tasks/
│   ├── active.md         ← This week / today
│   ├── backlog.md        ← Brain dump
│   └── archive/          ← Completed by month
├── Projects/             ← Bigger initiatives with their own context
├── Workflows/            ← Repeatable processes
├── Meetings/
│   ├── 1on1s/
│   ├── standups/
│   ├── suppliers/
│   └── one-offs/
├── Knowledge/
│   ├── Reference/        ← How the business works (entities, fulfilment, tax)
│   ├── People/           ← Stakeholder notes
│   ├── Research/         ← Market / competitor / customer research
│   └── Brand/            ← Voice, positioning, ingredient library
├── Templates/            ← Document skeletons
├── Tools/                ← Scripts and utilities
├── _Registry/
│   ├── Tools.md          ← Catalogue of integrations and APIs we use
│   ├── Secrets.md        ← Credentials register (placeholders here, real values local-only)
│   ├── MCPs.md           ← Connected MCP servers
│   └── Tags.md           ← Shared tags / conventions
└── _temp/                ← Scratch
```

## Key Commands (skills)

| Say | Does |
|-----|------|
| `/standup` | Morning briefing — calendar, top tasks, blockers |
| `/weekly-update` | End-of-week review and next-week plan |
| `/monthly-close` | Walk the multi-region P&L close (Xero x3 → consolidated) |
| `/marketing-review` | Pull MER / ROAS / spend across UK/US/EU |
| `/new-project [name]` | Spin up a `Projects/<name>/` with brief + decision log |

Skills live in `.claude/skills/`. Add and refine them as your processes settle.

## How to Work With Me

<!-- Claude: ask the team member to fill in their tone preferences during onboarding. -->

- **Tone:** TODO (casual / formal, British English by default)
- **Drafts:** match my voice, keep them short, propose one thing at a time
- **Numbers:** verify before quoting. UpCircle is multi-region in GBP / USD / EUR — always state which
- **When stuck:** ask. Better to answer a question than to read a wrong assumption

## Auto-tracking tools and secrets (important behaviour)

Whenever a tool, integration, or API is mentioned — in this CLAUDE.md, in conversation, in a project doc, anywhere — Claude should **proactively** maintain the registry:

1. **Check `_Registry/Tools.md`** for an existing entry for that tool. Match by service name (`shopify`, `xero`, `klaviyo`, etc.), not by phrasing.
2. **If it's not there, add it** to `_Registry/Tools.md` with:
   - Service name
   - What we use it for (one line)
   - Auth method (API key / OAuth / Bearer / cookie)
   - Required env var names
   - Status: `live` / `placeholder` / `planned`
3. **If a credential value is mentioned**, also add or update an entry in `_Registry/Secrets.md`. Real credential *values* should never be committed — store them in:
   - `_Registry/Secrets.local.md` (gitignored), or
   - the team's password manager
   The tracked `Secrets.md` register only lists *which* secrets exist and what env var name they bind to.
4. **Don't duplicate.** If the entry exists, update it in place.
5. **Tell me what you added** in one line at the end of your reply, e.g. *"Added Klaviyo to Tools.md, secret stub `KLAVIYO_API_KEY`."*

This is no-prompt-needed. The point is that next time anyone opens this OS, the integration is already documented.

## Connecting a new integration (be proactive)

When a new tool / integration / API needs to be connected, work the problem — don't bounce back with "not possible" after one failed attempt. Walk this ladder in order:

1. **Try an MCP first.** Check the MCP registry, the tool's docs, and `_Registry/MCPs.md`. If an official or community MCP exists, try it.
2. **If no MCP, search how others have done it.** GitHub, blog posts, dev forums. Someone has usually wired this tool to scripts or n8n / Zapier — that path almost always points at an underlying API.
3. **Look for the public API.**
   - Read the docs.
   - Check whether API access is gated to a paid plan or a specific tier. Many tools (e.g. Junip, RetentionX, MagicBrief) only expose APIs on Pro / Plus plans.
   - If gated: check which account / plan UpCircle is currently on (Settings page, billing dashboard, or ask the user). If the user is on a lower tier, **say so explicitly**: "API access needs the X plan, currently on Y, upgrade costs £Z/month — want me to do it / ask Will?". Don't silently give up.
4. **Reverse-engineer via the dashboard's private API.** Most modern dashboards are SPA frontends calling an internal JSON API. Use the Chrome MCP (or DevTools) to capture the network calls when performing the action manually, lift the auth headers / cookies, and script against them. Document the rotation cadence in `_Registry/Secrets.md` — these are usually short-lived. Existing examples in our stack: Writesonic JWT, RetentionX JWT, Joiin Cognito.
5. **If genuinely impossible**, say so — but only after you've tried 1–4 and can name *what* failed at each step.

The default disposition is "this is solvable, find the path". Bring back options, not blockers.

## Context Files

When starting work, Claude should read:

- `GOALS.md` — what we're optimising for this quarter
- `Tasks/active.md` — what's in flight right now
- `_Registry/Tools.md` + `_Registry/Secrets.md` — what we can connect to
- `Knowledge/Reference/business-overview.md` — entities, fulfilment, banking, accountants
- `Knowledge/Brand/about-upcircle.md` — brand story and voice

## Notes

- All files Markdown
- Use `[[wikilinks]]` to connect docs
- British English, no em dashes by default
