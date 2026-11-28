# Codegeist 2026: problem definition

*Defined 2026-11-28 from our research: 4 candidate teams researched and 100 evidence-based personas built.*

## 1. Problem statement

**Short version**
> Product changes that need privacy, legal or AI Act review reach in-house legal too late and without context. When a regulator, auditor or customer asks, the team can't prove the review happened.

**Full version**
> Privacy counsel and DPOs at software companies that run on Atlassian struggle to review risky product changes **before design is frozen**, and to **prove they did**. The signals that a feature touches personal data or AI (new data types, profiling, children, biometrics, chatbots, generated content) sit in Jira epics and Confluence specs spread across dozens of teams, while reviews are tracked in email, Slack and spreadsheets. Our Forge app brings **an early flag with context and a pre-filled legal request** to **Jira, Confluence and the legal JSM queue** at **the moment a spec or epic is written or changed**. Legal can then start reviews in time, product teams know when and how to ask, and everyone has an **evidence trail through to release**.

### Problems it solves (from the 100-persona ranking)
| Role | Code | Problem | Personas | Avg severity |
|---|---|---|---|---|
| **Core** | P1 | Legal learns about risky features too late | 33 | 4.1 |
| **Core** | P3 | Requests arrive without context, or not at all | 22 | 3.8 |
| **Core** | P6 | Can't prove a review happened | 31 | 4.0 |
| Supporting | P2 | No visibility across teams' work | 24 | 3.8 |
| Supporting | P4 | Specs change after review | 21 | 4.0 |
| Supporting | P5 | Releases ship without sign-off | 14 | 4.2 |
| Add-on (urgency hook) | P8 | AI feature inventory and AI Act duties | 36 | 4.1 (top problem for 10) |

- **Coverage:** P1–P6 together affect **84/100** personas and **52/57** of those using Atlassian, across all five segments.
- **Out of scope:** legal judgement and writing the DPIA (P10), tracking law changes (P19), cross-border transfers (P14), training (P16). The app **finds, routes and records**. People decide.

## 2. Who benefits: target audience

### Primary users (champion and main buyer): in-house privacy and legal
- **Roles:** Data Protection Officer, privacy counsel, head of privacy, product counsel, AI governance lead (persona: Aoife Brennan).
- **Situation:** small team (often 1–5) covering dozens of product squads.
  - In the persona set, 40/100 are under-resourced.
  - IAPP 2024: 70% say limited skills or resources hold them back.
  - 55% now also own AI governance.

### Secondary users: the other side of the review
- **Roles:** product managers, engineering managers, release managers.
- **Their top pain:** P3, "I don't know when or how to ask legal". Late reviews block their launches.
- **What they get:** clear guidance at spec time, and no surprise blocks at release.

### Also benefit
- **Legal operations:** the JSM queue gets requests with context.
- **Compliance, GRC and auditors:** evidence of review before release.
- **Executives:** fewer regulatory and launch-delay risks.
- **End users:** their data and their exposure to AI are reviewed before launch.

### Profile of the target organisation
| Attribute | Specification |
|---|---|
| Company type | Software, SaaS, platform or consumer-app companies that ship features using personal data or AI |
| Size | Best fit **200–5,000 employees** (mid-size to large), where product grows faster than the privacy team |
| Atlassian use | Jira for engineering work, Confluence for specs; JSM for legal intake helps but isn't required |
| Release cadence | Weekly to monthly |
| Review volume | Companies of 1,000–25,000 employees run ~170–310 assessments a year; 100–1,000 employees ~25 (IAPP via Keepabl, vendor) |
| Regions and laws | First EU/UK (GDPR, AI Act). Adaptable to India (DPDP), Brazil (LGPD), US state laws |
| Higher-exposure sectors | HR tech, health, fintech, edtech, children's products, AI-first products |
| Not the target | Teams without Atlassian; legal teams wanting full contract management; enterprises fully committed to OneTrust (possible integration later) |

## 3. How it meets the hackathon requirements

| Requirement | How we meet it |
|---|---|
| Built on Forge | A Forge app using Jira and Confluence event triggers, a Jira issue panel and global page, Confluence page integration, JSM request creation, Forge storage, and a Rovo agent with actions |
| Integrates at least one Atlassian product | Jira, Confluence, JSM and Rovo (Teamwork Graph optional) |
| Category | **Apps for Business Teams**: the brief names legal explicitly ("marketing, sales, HR, finance, support, or legal") |
| Theme: "Build with context" | Legal lacks the context that already exists in Jira and Confluence. The app brings it to them at the right moment. |
| Bonus prizes (a submission can win at most one) | **Best Agents** (`rovo:agent` with actions or skills: natural fit). Teamwork Graph (epic → spec → owner → release: optional). Marketplace (submit the listing early, and keep a separate app copy for the judges' install link). MCP (`rovo:mcp` tool "check feature for privacy triggers": stretch goal) |
| Runs on Atlassian | No data leaves Atlassian. AI runs through Rovo, data in Forge storage, so no paid Forge LLM is needed. |
| Works for judges | Install link set to "Sharing", plus a one-click sample-data loader (fake specs and epics) |
| Submission | Video under 5 minutes, public on YouTube (story: a product manager writes a spec → the app flags it → Aoife gets a ready request → release shows reviewed); description; technology explanation; English |
| Deadline | **Dec 22, 2026, 12:00 PT** (24 days from Nov 28) |

### Mapping to the judging criteria (20% each)
- **Technological Implementation:** event-driven screening across two products, comparing spec versions, linked JSM requests, a Rovo agent. More than a wrapper.
- **Design:** works for both sides (a product-manager panel, a legal dashboard, the JSM queue) with a clear first-run experience.
- **Potential Impact:** backed by regulator cases and by 84/100 personas, with a specific user and pain moment.
- **Innovation:** no tool found that watches Jira and Confluence to *start* reviews. OneTrust and TerraTrue wait for a person; Marketplace apps are manual registers.
- **Presentation:** a clear before-and-after story built on Aoife's real-world workarounds.

## 4. Significance: why it matters

- **The law requires early review.**
  - GDPR Art. 25 and Art. 35: the DPIA comes *before* processing.
  - EU AI Act Art. 50 transparency duties have applied since **2 Aug 2026**.
  - The researcher found the high-risk duties were delayed to Dec 2027 and Aug 2028. Recheck these dates against official sources before the pitch.
- **Regulators act on late reviews.**
  - The Irish DPC learned of Facebook Dating only days before launch, and the roll-out was postponed.
  - The UK ICO investigated Snap's "My AI" for an inadequate DPIA before launch.
  - The FTC's 2019 Facebook order made a privacy review of every product change a legal obligation.
- **Privacy teams are overloaded.** Small teams, more AI work, flat budgets: IAPP's median privacy budget is USD 375k.
- **It costs the business.** Late findings mean paused launches and rework, and product teams start to see legal as a blocker.
- **It's valuable to Atlassian.** It extends Jira, Confluence and JSM to legal teams, and showcases Rovo and Teamwork Graph as "context".
- **There's a gap in the market.** No competitor detects reviewable changes where the work is written.

## 5. Guardrails
- Not legal advice: the app flags and routes, and a qualified person decides.
- Never claims a feature is "compliant".
- Fake data only in the demo.
- The app itself follows privacy principles: no data leaves Atlassian, minimal permissions.

## 6. Success measures (for the pitch, to validate)
- Time from spec written to legal aware: **days or weeks → minutes**
- Share of releases where every flagged item has a review before shipping
- Time to produce an evidence pack: **days → seconds**
- Screening quality: acceptable false-positive rate, to measure on about 20 sample specs

## Sources
- [GDPR DPIA guidance (ICO)](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia/)
- [AI Act Art. 50](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50)
- [Irish DPC on Facebook Dating](https://techcrunch.com/?p=1945884)
- [ICO on Snap My AI](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2024/05/ico-warns-organisations-must-not-ignore-data-protection-risks-as-it-concludes-snap-my-ai-chatbot-investigation/)
- [FTC Facebook order](https://www.ftc.gov/news-events/news/press-releases/2019/07/ftc-imposes-5-billion-penalty-sweeping-new-privacy-restrictions-facebook)
- [IAPP Privacy Governance Report 2024](https://assets.contentstack.io/v3/assets/bltd4dd5b2d705252bc/blt201a85a6d13d0d6c/privacy_governance_report_2024_infographic.pdf)
- [Codegeist 2026 rules](https://codegeist2026.devpost.com/rules)
