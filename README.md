# Prepin Tech Hiring Index

Monthly open data on US engineering hiring: how many engineering and data roles are open, in which role families, how many are new, how many are remote, and which companies hire the most. Free to reuse under CC BY 4.0.

**Latest edition: November 2026** (snapshot 2026-11-25) · Full write-up with charts: [prepin.ai/hiring-index/2026-11](https://prepin.ai/hiring-index/2026-11/)

## November 2026 at a glance

- **41,566** open US engineering and data roles at **5,213** companies
- **3,196** posted in the last 30 days
- **15.4%** marked remote by the employer

### By role family

| Role family | Open roles | New (30 days) | Remote |
|---|---|---|---|
| Other engineering | 13,090 | 1,479 | 14.0% |
| DevOps, SRE and infrastructure | 6,787 | 261 | 17.3% |
| Software engineering (general) | 5,734 | 432 | 13.8% |
| Machine learning and AI | 5,411 | 238 | 18.8% |
| Security | 2,337 | 161 | 20.2% |
| Embedded and hardware | 2,157 | 163 | 4.1% |
| Data engineering and analytics | 1,408 | 78 | 18.2% |
| QA and test | 1,276 | 110 | 9.1% |
| Full-stack | 1,049 | 54 | 16.8% |
| Backend | 906 | 56 | 21.5% |
| Engineering management | 670 | 109 | 20.3% |
| Frontend | 382 | 24 | 19.4% |
| Mobile | 359 | 31 | 17.8% |

### Companies with the most open engineering roles

| # | Company | Open roles |
|---|---|---|
| 1 | [Anduril Industries](https://prepin.ai/companies/anduril/) | 3,273 |
| 2 | [SpaceX](https://prepin.ai/companies/spacex/) | 1,446 |
| 3 | [JPMorganChase](https://prepin.ai/companies/jpmorganchase/) | 589 |
| 4 | [Google](https://prepin.ai/companies/google/) | 564 |
| 5 | [Apple](https://prepin.ai/companies/apple/) | 457 |
| 6 | [Relativity Space](https://prepin.ai/companies/relativity-space/) | 437 |
| 7 | [OpenAI](https://prepin.ai/companies/openai/) | 414 |
| 8 | [Langan Engineering & Environmental Services](https://prepin.ai/companies/langan-engineering-and-environmental-services/) | 408 |
| 9 | [Accenture Federal Services](https://prepin.ai/companies/accenture-federal-services/) | 366 |
| 10 | [NVIDIA](https://prepin.ai/companies/nvidia/) | 365 |

## Files

| Path | What |
|---|---|
| [`data/2026-11/prepin-tech-hiring-index-2026-11.csv`](data/2026-11/prepin-tech-hiring-index-2026-11.csv) | All tables of the edition in one CSV: `section, name, open_us_engineering_roles, new_last_30_days, remote_share, snapshot_date` |
| [`data/2026-11/edition.json`](data/2026-11/edition.json) | The same edition as JSON, with totals and method |

A new folder is added each month (`data/YYYY-MM/`).

## Method

- **Source:** Prepin job catalogue: public listings from company career sites and job boards, re-checked for liveness daily.
- **Filters:** Open roles located in the United States (a US city or state, or "United States", in the location) whose role family is engineering or data; the "Remote" pseudo-employer excluded.
- **Role families:** Role families are assigned from the job title by keyword (for example "backend", "iOS", "machine learning"); titles with no match count as other engineering.
- **Deduplication:** One posting per company, title and location.
- **New roles:** Posted in the 30 days before the snapshot date.
- **Remote:** Work model marked remote by the employer.
- **Pay:** Not reported: pay ranges are not yet in the public catalogue feed.

Limits: role families come from title keywords, so "Other engineering" includes some non-software engineering roles (civil, electrical). The catalogue covers companies Prepin tracks, not every US employer.

## License and citation

Data: [CC BY 4.0](LICENSE). Cite as:

> Prepin Tech Hiring Index, November 2026. Prepin LLC. https://prepin.ai/hiring-index/2026-11/

Questions or a custom cut of the data (by city, role or company): hi@prepin.ai.
