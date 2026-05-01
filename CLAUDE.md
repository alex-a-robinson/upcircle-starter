# CLAUDE.md

Entry point for Claude Code working in Will's UpCircle operating system. Read this first.

## Who I Am

**Will Brightman** — co-founder / operator at **UpCircle Beauty**, a multi-region DTC skincare brand selling repurposed-ingredient products in the UK, US and EU.

- **Role:** running the business day-to-day with my sister Anna; finance, ops, marketing oversight
- **Entities:** Optiat Ltd t/a UpCircle Beauty (UK), UpCircle US, UpCircle EU (Ireland)
- **Primary channel:** DTC via Shopify (3 storefronts), driven mostly by Meta Ads
- **Adjacent:** Amazon Vendor, TikTok Shop, B2B / wholesale, retention via Klaviyo + Skio subscriptions

## What This System Is

A workspace where I run the business with Claude as a thinking partner. It holds:

1. Goals, what I own, who the stakeholders are
2. Active tasks and longer-running projects
3. Repeatable workflows (monthly P&L close, weekly marketing review, etc.)
4. Meeting notes (team, suppliers, agency calls)
5. Reference knowledge that doesn't fit anywhere else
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
├── Workflows/            ← Repeatable processes (monthly close, weekly MER review…)
├── Meetings/
│   ├── 1on1s/            ← Alex, Anna, agency leads
│   ├── standups/
│   ├── suppliers/        ← Manufacturer, fulfilment, logistics calls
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

Skills live in `.claude/skills/` — fill them in as we settle on processes.

## How to Work With Me

- **Tone:** concise, direct, British English, no em dashes, no fluff.
- **Numbers:** verify before quoting. UpCircle is multi-region in GBP / USD / EUR — always state which.
- **Drafts for me:** match my voice, keep them short, propose one thing at a time.
- **When stuck:** ask. I'd rather answer a question than read a wrong assumption.

## Auto-tracking tools and secrets (important behaviour)

Whenever Will mentions a tool, integration, or API — in this CLAUDE.md, in conversation, in a project doc, anywhere — Claude should **proactively** maintain the registry:

1. **Check `_Registry/Tools.md`** for an existing entry for that tool. Match by service name (`shopify`, `xero`, `klaviyo`, etc.), not by phrasing.
2. **If it's not there, add it** to `_Registry/Tools.md` with:
   - Service name
   - What we use it for (one line)
   - Auth method (API key / OAuth / Bearer / cookie)
   - Required env var names
   - Status: `live` / `placeholder` / `planned`
3. **If a credential value is mentioned**, also add a stub page in `_Registry/Secrets.md` (or update the existing one). Real credential *values* should never be committed to a public repo — store them in:
   - `_Registry/Secrets.local.md` (gitignored), or
   - the user's password manager
   The public `Secrets.md` register only lists *which* secrets exist and what env var name they bind to.
4. **Don't duplicate.** If the entry exists, update it in place — don't create a second one.
5. **Tell me what you added** in one line at the end of your reply, e.g. *"Added Klaviyo to Tools.md, secret stub `KLAVIYO_API_KEY`."*

This is a no-prompt-needed behaviour. The point is that next time I (or Claude) open this OS, the integration is already documented.

## Context Files

When starting work, Claude should read:

- `GOALS.md` — what we're optimising for this quarter
- `Tasks/active.md` — what's in flight right now
- `_Registry/Tools.md` + `_Registry/Secrets.md` — what we can connect to

## Current Context

- **Operating system rolled out:** May 2026, paired with Claude Code onboarding from Alex Robinson (Begly).
- **Big bet:** consolidated multi-region finance + marketing efficiency reporting, automated end-to-end.
- **Open work:** Xero EU re-authorisation pending; Klaviyo and Outlook secrets still to be provisioned.

## Notes

- All files Markdown.
- Use `[[wikilinks]]` to connect docs.
- Don't add em dashes to anything written for me.
