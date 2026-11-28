# FirstLook

**Legal sees it before it's built.**

FirstLook is an Atlassian Forge app for Jira, Confluence and Jira Service Management. It spots product changes that need privacy, legal or AI Act review **as they are written**, sends them to the legal team with context, and keeps a review trail through to release. Legal gets the first look, not the last.

> Status: problem definition and research complete. The app is in design. Built for Atlassian Codegeist 2026.

## The problem

Product changes that need privacy, legal or AI Act review reach in-house legal **too late and without context**. When a regulator, auditor or customer asks, teams **can't prove the review happened**.

The signs that a feature needs review (new personal data, profiling, children, biometrics, chatbots, AI-generated content) sit in Jira epics and Confluence specs across dozens of teams. Reviews, meanwhile, are tracked in email, Slack and spreadsheets.

Across 100 research-based personas, the problems FirstLook targets (P1–P6) affect **84/100**, and **52/57** of those who use Atlassian:

| Code | Problem | Personas | Avg severity |
|---|---|---|---|
| P1 | Legal learns about risky features too late | 33 | 4.1 |
| P6 | Can't prove a review happened | 31 | 4.0 |
| P2 | No visibility across teams' work | 24 | 3.8 |
| P3 | Requests arrive without context, or not at all | 22 | 3.8 |
| P4 | Specs change after review | 21 | 4.0 |
| P8 | AI inventory and AI Act duties (add-on) | 36 | 4.1 |

Full definition: [`docs/problem-statement.md`](docs/problem-statement.md).

## Who it's for

- **Primary users:** in-house privacy and legal teams (DPO, privacy counsel, product counsel, AI governance lead), usually 1–5 people covering many product squads. Persona: [Aoife Brennan](docs/research/personas/aoife-brennan.md).
- **Secondary users:** product, engineering and release managers, who need to know when and how to ask legal.
- **Best-fit organisations:** software and SaaS companies with 200–5,000 employees that use Jira and Confluence and ship features using personal data or AI. EU/UK first, adaptable to other privacy laws.

## How it works (planned)

1. **Watch:** Forge triggers fire when Jira epics or Confluence specs are created or changed.
2. **Screen:** a Rovo agent checks the text against published DPIA criteria and EU AI Act transparency triggers.
3. **Route:** flagged items get a panel on the epic and a pre-filled request in the legal JSM queue, linked to the epic and the spec.
4. **Track:** spec edits after sign-off ask for re-review, and the Jira release shows legal readiness.
5. **Evidence:** a time-stamped trail runs from flag to request, sign-off and release.

**Atlassian products:** Jira, Confluence, Jira Service Management, Rovo, and optionally Teamwork Graph.
**Runs on Atlassian:** no data leaves the Atlassian platform.

## Guardrails

- FirstLook is not legal advice. It flags and routes, and a qualified person decides.
- It never claims that a feature is "compliant".
- Demos use fake data only.

## Repository layout

```
docs/
  problem-statement.md      full problem definition, audience, significance
  research/
    teams/                  research on 4 candidate teams (JSON + summary)
    personas/               100 personas (JSON, CSV), problem ranking, method
app/                        Forge app (coming next)
```
