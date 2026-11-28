# Primary persona: Aoife Brennan

*Fictional composite. The name, company and personal details are invented. The role, workload and problems are drawn from the research in this folder and [`../teams/legal.json`](../teams/legal.json).*

| | |
|---|---|
| **Age** | 34 |
| **Role** | Senior Privacy Counsel & Data Protection Officer (DPO). Since 2025, also the company's AI governance lead. |
| **Company** | **Fernhill** (fictional): HR and payroll SaaS, Dublin, Ireland. 1,400 employees, customers across the EU. |
| **Engineering** | About 300 engineers in 35 Jira teams, shipping weekly. Specs live in Confluence. |
| **Her team** | Herself and one privacy analyst, within a 6-person legal team |
| **Background** | Irish solicitor. 5 years in data protection at a law firm. IAPP CIPP/E. Fernhill's first privacy hire. |
| **Workload** | About 150 privacy reviews a year, plus vendor reviews, customer data-processing agreements, breach assessments and AI governance |
| **Goal** | Every feature that touches personal data or AI is reviewed before design is frozen, without legal becoming "the team that slows product down" |

> *"I don't need to read every ticket. I need to know about the five that matter, before they're built."*

## A typical day

| Time | What she does |
|---|---|
| 08:30 | Triages ~40 emails and Slack pings ("quick privacy question?") |
| 09:30 | Reviews a new vendor's data processing agreement |
| 11:00 | Spots an AI feature she's never heard of in the release notes |
| 12:00 | Chases the product manager: "the spec's in Confluence" (30 pages, edited 6 times) |
| 14:00 | Runs a DPIA workshop for a feature that is already half-built |
| 16:00 | Updates the record-of-processing spreadsheet by hand |
| 17:30 | Writes an AI Act readiness update for the general counsel |

**Recent incident:** an AI "Smart Shift Planner" that scores employees reached beta with 3 customers before she heard of it. Scoring employees with new technology means a DPIA is needed. The launch paused for 3 weeks and the product manager blamed legal.

## Her problems, and what FirstLook does about them

| # | Problem | Code | FirstLook | Atlassian pieces | Who decides |
|---|---|---|---|---|---|
| 1 | Hears about risky features too late | P1 | ✅ Core | Forge triggers on epics and Confluence pages; Rovo screening against DPIA criteria and AI Act triggers | Aoife |
| 2 | Can't watch 35 teams' work | P2 | ✅ Core | Privacy dashboard (Jira global page); Teamwork Graph for owners and links | Aoife |
| 3 | Requests arrive without context, or not at all | P3 | ✅ Core | Pre-filled request in the legal JSM queue, linked to the epic and spec | Legal ops |
| 4 | Specs change after sign-off | P4 | ✅ | Confluence page versions trigger a re-review | Aoife |
| 5 | Releases ship with unreviewed items | P5 | ✅ | Legal-readiness panel on the Jira release | Release manager + Aoife |
| 6 | Hard to prove a review happened before launch | P6 | ✅ By-product | Time-stamped trail: flag → request → sign-off → release | Aoife |
| 7 | The same "Do I need a DPIA?" questions | P7 | ◐ | Rovo agent pre-checks the feature, then hands off to legal | Aoife |
| 8 | AI inventory and AI Act transparency status out of date | P8 | ◐ Stretch | Draft inventory entries from flagged AI features | Aoife |
| 9 | Record of processing goes stale | P9 | ◐ Stretch | Draft record updates from shipped features | Privacy analyst |
| 10 | Legal judgement, writing the DPIA, consulting the regulator | P10 | ❌ Human | None: FirstLook only finds, routes and records | Aoife and legal |
