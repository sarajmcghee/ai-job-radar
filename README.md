# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-04** — tracking **2,789 open remote roles** across **87 companies** (787 of them engineering roles). 1,685 postings disclose pay. **85 appeared today.**

<sub>Remote-only: 14,225 postings were collected across all locations and 19.6% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 787 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 340 | 43.2% |
| 2 | Observability | Practices | 283 | 36.0% |
| 3 | AI Agents | LLM & GenAI | 246 | 31.3% |
| 4 | Distributed Systems | Practices | 238 | 30.2% |
| 5 | LLMs | LLM & GenAI | 238 | 30.2% |
| 6 | Machine Learning | ML Fundamentals | 236 | 30.0% |
| 7 | Kubernetes | Infra & Cloud | 236 | 30.0% |
| 8 | Go | Languages | 233 | 29.6% |
| 9 | AWS | Infra & Cloud | 218 | 27.7% |
| 10 | TypeScript | Languages | 173 | 22.0% |
| 11 | Statistics | ML Fundamentals | 160 | 20.3% |
| 12 | CI/CD | Practices | 142 | 18.0% |
| 13 | GCP | Infra & Cloud | 139 | 17.7% |
| 14 | Terraform | Infra & Cloud | 133 | 16.9% |
| 15 | SQL | Languages | 124 | 15.8% |
| 16 | Data Pipelines | Data Engineering | 105 | 13.3% |
| 17 | React | Frameworks & Libraries | 104 | 13.2% |
| 18 | Java | Languages | 92 | 11.7% |
| 19 | Azure | Infra & Cloud | 79 | 10.0% |
| 20 | Snowflake / BigQuery | Data Engineering | 70 | 8.9% |
| 21 | Security | Practices | 67 | 8.5% |
| 22 | Airflow | Data Engineering | 66 | 8.4% |
| 23 | Rust | Languages | 64 | 8.1% |
| 24 | Evals | LLM & GenAI | 64 | 8.1% |
| 25 | Spark | Data Engineering | 60 | 7.6% |
| 26 | Docker | Infra & Cloud | 56 | 7.1% |
| 27 | Kafka | Data Engineering | 56 | 7.1% |
| 28 | MCP | LLM & GenAI | 52 | 6.6% |
| 29 | Linux | Infra & Cloud | 50 | 6.4% |
| 30 | AI Safety | LLM & GenAI | 43 | 5.5% |
| 31 | Recommender Systems | ML Fundamentals | 40 | 5.1% |
| 32 | Prompt Engineering | LLM & GenAI | 39 | 5.0% |
| 33 | Databricks | Data Engineering | 38 | 4.8% |
| 34 | PyTorch | Frameworks & Libraries | 37 | 4.7% |
| 35 | MLOps | Practices | 32 | 4.1% |
| 36 | dbt | Data Engineering | 32 | 4.1% |
| 37 | RAG | LLM & GenAI | 31 | 3.9% |
| 38 | Multimodal | LLM & GenAI | 28 | 3.6% |
| 39 | Deep Learning | ML Fundamentals | 28 | 3.6% |
| 40 | GPU Clusters | Infra & Cloud | 28 | 3.6% |

</details>

## Movers

Change in share of postings since 2026-11-27, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Kubernetes | +1.11 | | React | -0.71 |
| Snowflake / BigQuery | +0.74 | | TypeScript | -0.25 |
| Terraform | +0.70 | | Linux | -0.20 |
| Machine Learning | +0.63 | | dbt | -0.14 |
| Statistics | +0.62 | | Evals | -0.14 |
| Observability | +0.57 | | LLMs | -0.13 |
| AWS | +0.53 | | Fine-tuning | -0.13 |
| Data Pipelines | +0.53 | | MCP | -0.13 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,155 | 41.4% |
| swe | 420 | 15.1% |
| other | 402 | 14.4% |
| ops | 239 | 8.6% |
| product | 206 | 7.4% |
| infra | 177 | 6.3% |
| ml-ai | 81 | 2.9% |
| data | 65 | 2.3% |
| research | 44 | 1.6% |

## Disclosed pay, remote engineering roles

532 of 787 engineering postings (68%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $201,500 |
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
| Snorkel AI | $312,500 |
| Discord | $310,000 |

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


<sub>Generated 2026-12-04T16:40:04+00:00 · 8 board(s) unreachable this run</sub>
