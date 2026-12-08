# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-08** — tracking **2,596 open remote roles** across **85 companies** (713 of them engineering roles). 1,566 postings disclose pay. **53 appeared today.**

<sub>Remote-only: 13,986 postings were collected across all locations and 18.6% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 713 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 311 | 43.6% |
| 2 | Observability | Practices | 246 | 34.5% |
| 3 | Distributed Systems | Practices | 221 | 31.0% |
| 4 | Machine Learning | ML Fundamentals | 217 | 30.4% |
| 5 | Go | Languages | 215 | 30.2% |
| 6 | Kubernetes | Infra & Cloud | 213 | 29.9% |
| 7 | AI Agents | LLM & GenAI | 210 | 29.5% |
| 8 | LLMs | LLM & GenAI | 208 | 29.2% |
| 9 | AWS | Infra & Cloud | 192 | 26.9% |
| 10 | TypeScript | Languages | 138 | 19.4% |
| 11 | Statistics | ML Fundamentals | 130 | 18.2% |
| 12 | CI/CD | Practices | 130 | 18.2% |
| 13 | GCP | Infra & Cloud | 125 | 17.5% |
| 14 | Terraform | Infra & Cloud | 121 | 17.0% |
| 15 | SQL | Languages | 116 | 16.3% |
| 16 | Data Pipelines | Data Engineering | 96 | 13.5% |
| 17 | Java | Languages | 85 | 11.9% |
| 18 | React | Frameworks & Libraries | 85 | 11.9% |
| 19 | Airflow | Data Engineering | 65 | 9.1% |
| 20 | Snowflake / BigQuery | Data Engineering | 64 | 9.0% |
| 21 | Azure | Infra & Cloud | 62 | 8.7% |
| 22 | Evals | LLM & GenAI | 60 | 8.4% |
| 23 | Rust | Languages | 59 | 8.3% |
| 24 | Spark | Data Engineering | 58 | 8.1% |
| 25 | Security | Practices | 57 | 8.0% |
| 26 | Kafka | Data Engineering | 55 | 7.7% |
| 27 | Linux | Infra & Cloud | 50 | 7.0% |
| 28 | Docker | Infra & Cloud | 47 | 6.6% |
| 29 | MCP | LLM & GenAI | 42 | 5.9% |
| 30 | AI Safety | LLM & GenAI | 40 | 5.6% |
| 31 | PyTorch | Frameworks & Libraries | 35 | 4.9% |
| 32 | Recommender Systems | ML Fundamentals | 35 | 4.9% |
| 33 | Databricks | Data Engineering | 34 | 4.8% |
| 34 | MLOps | Practices | 30 | 4.2% |
| 35 | Multimodal | LLM & GenAI | 28 | 3.9% |
| 36 | Deep Learning | ML Fundamentals | 28 | 3.9% |
| 37 | dbt | Data Engineering | 28 | 3.9% |
| 38 | Prompt Engineering | LLM & GenAI | 27 | 3.8% |
| 39 | RAG | LLM & GenAI | 27 | 3.8% |
| 40 | GPU Clusters | Infra & Cloud | 26 | 3.6% |

</details>

## Movers

Change in share of postings since 2026-11-30, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Kubernetes | +0.92 | | TypeScript | -1.20 |
| Snowflake / BigQuery | +0.86 | | React | -0.85 |
| SQL | +0.82 | | Observability | -0.81 |
| Spark | +0.62 | | Azure | -0.50 |
| Machine Learning | +0.58 | | LLMs | -0.45 |
| Terraform | +0.58 | | Security | -0.44 |
| Data Pipelines | +0.46 | | AI Agents | -0.43 |
| Databricks | +0.42 | | MCP | -0.34 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,052 | 40.5% |
| other | 401 | 15.4% |
| swe | 364 | 14.0% |
| ops | 236 | 9.1% |
| product | 194 | 7.5% |
| infra | 176 | 6.8% |
| ml-ai | 76 | 2.9% |
| data | 60 | 2.3% |
| research | 37 | 1.4% |

## Disclosed pay, remote engineering roles

491 of 713 engineering postings (69%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
| Median | $228,950 |
| 75th | $260,450 |
| 90th | $305,000 |

<details><summary>Highest disclosed engineering bands by company</summary>

| Company | Top posted midpoint |
|---|---:|
| Anthropic | $675,000 |
| OpenAI | $455,500 |
| Pinterest | $371,087 |
| Cohere | $362,500 |
| Reddit | $351,000 |
| Agility Robotics | $329,500 |
| Coinbase | $320,142 |
| Instacart | $312,500 |
| Discord | $310,000 |
| GitLab | $288,000 |

</details>

## Who is hiring most

![Top companies](docs/charts/companies.svg)

---

## How this works

Every day at 08:00 UTC a GitHub Actions workflow queries the public job-board APIs of the companies in [`config/companies.json`](config/companies.json) — Greenhouse, Lever and Ashby all expose unauthenticated JSON endpoints. Each posting's description is scanned for the ~66 technologies defined in [`config/skills.json`](config/skills.json), then the description text is discarded and only the derived record is stored.

| Path | What it holds |
|---|---|
| `data/trends.csv` | One row per skill per day — the long-run time series |
| `data/seen.csv` | Every posting id and the date it first appeared |
| `data/snapshots/<week>.json.gz` | Full postings, archived weekly |
| `data/summary.json` | Aggregates for the latest run |
| `config/companies.json` | Tracked companies and their ATS slugs |
| `config/profile.json` | Your skills — drives the daily match issue |
| `config/settings.json` | `remote_only` and other pipeline switches |

### Adding a company

Job boards are keyed by an ATS slug that has to be discovered. Append `Name,slug-guess` lines to a text file and run the prober, which tries all three platforms and keeps whatever answers:

```bash
python src/probe_slugs.py candidates.txt > config/companies.json
```

### Caveats

- Skills are matched by keyword, so a description that merely mentions a technology counts the same as one that requires it.
- Company boilerplate repeated across most of a company's postings is stripped before matching; without that, an "About us" blurb would register as a skill on every role.
- Coverage is limited to companies using Greenhouse, Lever or Ashby. Firms on Workday and Taleo are absent, which skews toward startups and scale-ups.
- Counts include every posted location for a role, so widely-posted roles are represented more than once.
- Remote status comes from each board's own field where one exists and from the posted location otherwise. Ashby's `isRemote` is ignored because boards set it true on hybrid onsite roles; its `workplaceType` is used instead.


<sub>Generated 2026-12-08T20:01:48+00:00 · 10 board(s) unreachable this run</sub>
