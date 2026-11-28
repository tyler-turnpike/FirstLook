# Legal & privacy personas (100): method and results

Built 2026-11-28 for Codegeist 2026 problem discovery (approach B: in-house legal and privacy work triggered by product changes).

## Method
- 100 **fictional composite** personas in 5 segments of 20. Names, companies and personal details are invented.
- Each persona is grounded in public content: job postings, articles, forum threads, public posts that appeared in search results, professional-body surveys and regulator cases. There are 298 distinct source URLs in total.
- No real individual was profiled. No login walls were bypassed. No personal profile URLs are stored.
- Every problem is tagged with one of 20 fixed codes (see BRIEF.md), with a severity from 1 to 5 and a frequency.
- Forge-fit weights (yes = 1, partly = 0.5, indirect = 0.25, no = 0) are our own assessment. Opportunity = severity points × Forge fit.
- Limits: these personas are built from research, not a statistical survey. Counts show where public evidence concentrates, not true market prevalence. Confidence ratings: 18 high, 73 medium, 9 low. Validate with real interviews.

## Problem ranking

| Rank | Code | Problem | Personas | Avg severity | Atlassian users | Forge fit | Opportunity |
|---|---|---|---|---|---|---|---|
| 1 | P1 | Learns about risky features too late | 33 | 4.12 | 18 | yes | 136.0 |
| 2 | P6 | Hard to evidence reviews (audit trail) | 31 | 4.0 | 19 | yes | 124.0 |
| 3 | P2 | No visibility across teams' work | 24 | 3.83 | 19 | yes | 92.0 |
| 4 | P3 | Requests lack context / intake bypassed | 22 | 3.82 | 17 | yes | 84.0 |
| 5 | P4 | Specs change after review | 21 | 3.95 | 11 | yes | 83.0 |
| 6 | P8 | AI inventory & AI Act duties | 36 | 4.06 | 22 | partly | 73.0 |
| 7 | P15 | Contract & DPA volume, customer commitments | 29 | 4.07 | 16 | partly | 59.0 |
| 8 | P5 | Releases ship without sign-off | 14 | 4.21 | 9 | yes | 59.0 |
| 9 | P11 | Vendor / third-party review backlog | 28 | 4.04 | 18 | partly | 56.5 |
| 10 | P17 | Marketing, consent, cookies, claims | 22 | 4.18 | 10 | partly | 46.0 |
| 11 | P20 | Under-resourced / prioritisation | 40 | 3.83 | 24 | indirect | 38.2 |
| 12 | P9 | RoPA / data maps stale | 17 | 4.0 | 11 | partly | 34.0 |
| 13 | P10 | Writing DPIAs takes too long | 15 | 4.13 | 7 | partly | 31.0 |
| 14 | P7 | Repetitive basic questions | 18 | 3.33 | 10 | partly | 30.0 |
| 15 | P13 | Breach assessment under deadlines | 14 | 4.0 | 6 | partly | 28.0 |
| 16 | P12 | DSAR volume & deadlines | 11 | 3.45 | 6 | partly | 19.0 |
| 17 | P99 | Other | 5 | 3.6 | 3 | varies | 4.5 |
| 18 | P18 | Open-source licence compliance | 2 | 3.0 | 1 | partly | 3.0 |
| 19 | P19 | Keeping up with changing laws | 39 | 3.67 | 13 | no | 0.0 |
| 20 | P14 | Cross-border transfers / localisation | 19 | 4.0 | 9 | no | 0.0 |
| 21 | P16 | Training & privacy culture | 15 | 3.0 | 8 | no | 0.0 |

## Cluster coverage
- At least one of P1–P6 (the review process for product changes): **84/100** personas, and **52/57** of those who use or likely use Atlassian. Every segment is covered.
- P1–P6 plus P8 (AI Act): **88/100**, and 54/57 Atlassian users.
- P8 (AI inventory and AI Act duties) is most often the persona's top problem (10 personas).

## Files
- `personas_all.json`: the full records
- `personas_flat.csv`: one row per persona
- `problem_ranking.json`
- `personas.xlsx`
- `batch_A..E.json`: the raw batches
- `BRIEF.md`: the research brief and problem codes
