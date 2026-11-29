# TEIN Headquarters

An AI operating structure for running TEIN and Genjustsu: you at the top, an Advisory Council beside you, a Chief of Staff who runs the floor, and six department heads who do the work.

Open **[`island.html`](island.html)** for the living 3D HQ island (bots carry real briefs between buildings, day/night cycle, click any building), or **[`index.html`](index.html)** for the org chart. Both open straight in a browser.

## Org chart

```mermaid
flowchart TD
    F["Founder<br/>final say"]
    C["Advisory Council<br/>Strategist · Skeptic · Customer · Operator · Technologist"]
    COS["Chief of Staff<br/>intake · routing · board · reports"]
    TS["Trust & Safety<br/>can block any release"]
    BA["Business Advisor"]
    MON["HQ Monitor<br/>daily report"]
    LC["Legal Counsel (AI)"]
    FIN["Finance & Accounting"]
    M["Marketing"]
    MS["Media Studio"]
    PE["Product & Engineering"]
    GA["Growth & Analytics"]
    CP["Community & Partnerships"]

    F --- C
    F --> COS
    C -. advises .-> COS
    COS --> M & MS & PE & GA & CP & LC & FIN
    F --- BA
    COS --- MON
    MON -. audits .-> M & MS & PE & GA & CP & LC & FIN & TS
    TS -. reviews .-> M & MS & PE & CP
    TS -. escalates .-> F
```

## The tiers

| Tier | Seat | Does | File |
|------|------|------|------|
| 0 | **Founder** | Sets priorities. Approves money, publishing, likeness use, HD spend, releases. | `board/priorities.md` |
| 1 | **Advisory Council** | Pressure-tests high-stakes decisions. Advises only. | `.claude/agents/advisory-council.md` |
| 1 | **Chief of Staff** | Your single point of contact. Turns goals into briefs, routes them, tracks the board, reports back. | `.agents/skills/headquarters/SKILL.md` |
| 2 | **Marketing** | Positioning, tein.ai copy, launches, email, SEO, social, ads strategy. | `.claude/agents/marketing-director.md` |
| 2 | **Media Studio** | Showcase reels, demos, GIFs, thumbnails, video calendar. Runs the Genjustsu workflow. | `.claude/agents/media-director.md` |
| 2 | **Product & Engineering** | Roadmap, bugs, tests, releases, setup reliability. | `.claude/agents/product-engineering-lead.md` |
| 2 | **Growth & Analytics** | Scorecard, funnel, experiments, cost per clip. | `.claude/agents/growth-analytics-lead.md` |
| 2 | **Community & Partnerships** | GitHub community, contributors, creators, Enhancor partnership. | `.claude/agents/community-partnerships-lead.md` |
| 1 | **Business Advisor** | One-to-one founder mentor: focus, sequencing, business model. Advises only. | `.claude/agents/business-advisor.md` |
| 1 | **HQ Monitor** | Chief of Staff's assistant: audits all work, checks decisions against the gates, writes the daily per-project report. | `.claude/agents/hq-monitor.md` |
| 2 | **Legal Counsel (AI)** | Trademarks, terms, releases, attorney briefs, legal calendar. Not a lawyer. | `.claude/agents/legal-counsel.md` |
| 2 | **Finance & Accounting** | Budget ledger, credit spend vs caps, subscriptions, unit economics. Not a CPA. | `.claude/agents/finance-accountant.md` |
| 2 | **Trust & Safety** | Consent, disclosure, claims, licensing. Can block anything. | `.claude/agents/trust-safety-officer.md` |

## How to use it

In Claude Code, from this folder:

```
Use the headquarters skill. Chief of Staff: <your goal>
```

Examples:

- "Chief of Staff, plan the Genjustsu v1 launch for next month."
- "Convene the council: should TEIN charge for hosted Genjustsu or stay open-source only?"
- "Have Media Studio script three 15-second reels for the waitlist push."
- "Give me this week's HQ brief."

You can also call a department directly: "Use the marketing-director agent to rewrite the tein.ai hero."

Other coding agents (Codex, Cursor) can follow the same files: read the skill, then adopt the department file as a role.

## Routing table

| If the request is about… | Goes to | Council first? |
|---------------------------|---------|----------------|
| Pricing, positioning, launch timing, partnerships | Council → owning department | Yes |
| Copy, landing page, email, SEO, social | Marketing | No |
| Video, reels, demos, GIFs | Media Studio (+ T&S if a real person appears) | No |
| Bugs, features, setup, releases | Product & Engineering | Only for big roadmap bets |
| Numbers, funnels, experiments, costs | Growth & Analytics | No |
| Issues, contributors, creators, partners | Community & Partnerships | For partner terms |
| Consent, likeness, claims, licensing | Trust & Safety | No |
| Trademarks, contracts, terms, attorney prep | Legal Counsel (AI) | For big legal bets |
| Budgets, credits, subscriptions, pricing math | Finance & Accounting | No |
| "What should I focus on?" | Business Advisor | No |

## Approval gates

The Chief of Staff stops and asks you before:

1. Spending money (ads, paid generations, HD upgrades, tools).
2. Publishing anything under the TEIN or Genjustsu name.
3. Using any real person's face or voice.
4. Changing pricing, partner terms or legal text.
5. Pushing to `main`, tagging a release, or deleting data.

## Operating rhythm

| Cadence | Meeting | Output |
|---------|---------|--------|
| Daily | HQ Monitor report | `out/reports/YYYY-MM-DD.md`, sent by the Chief of Staff |
| Monday | Priorities | Week's briefs on `board/board.md` |
| Daily (optional) | Standup | Shipped / in progress / blocked |
| Friday | Weekly brief | `templates/weekly-brief.md` filled in, scorecard updated |
| Monthly | Council review | Updated `board/priorities.md`, entries in `board/decision-log.md` |

## Folder map

```
headquarters/
├── README.md            this file
├── island.html          3D animated HQ island (open in a browser)
├── index.html           visual org chart (open in a browser)
├── vault.html           Finance's token & credit vault (open in a browser)
├── board/
│   ├── priorities.md    the founder's current goals (edit this first)
│   ├── board.md         task board: backlog → in progress → review → done
│   ├── scorecard.md     weekly metrics, each with a source
│   └── decision-log.md  decisions and why
├── templates/
│   ├── brief.md         department brief
│   └── weekly-brief.md  Friday report
└── out/                 department deliverables (out/marketing, out/media, …)
.agents/skills/headquarters/SKILL.md   Chief of Staff operating manual
.agents/product-marketing.md           product facts every department reads
.claude/agents/*.md                    Council and department heads
```

## Recommended next additions

- **Finance & Ops seat** once API spend or contractors become regular: budget, runway, invoices.
- **Scheduled weekly brief**: a Friday task that runs the Chief of Staff report automatically.
- **Customer research loop**: five user interviews a month, summarized into `.agents/product-marketing.md`.
- **Install Marketing Skills** so Marketing and Media load real playbooks: `npx skills add coreyhaines31/marketingskills` (or your fork).
