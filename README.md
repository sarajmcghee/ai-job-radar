# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-03** — tracking **2,778 open remote roles** across **85 companies** (803 of them engineering roles). 1,666 postings disclose pay. **60 appeared today.**

<sub>Remote-only: 14,259 postings were collected across all locations and 19.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 803 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 349 | 43.5% |
| 2 | Observability | Practices | 290 | 36.1% |
| 3 | AI Agents | LLM & GenAI | 255 | 31.8% |
| 4 | LLMs | LLM & GenAI | 255 | 31.8% |
| 5 | Kubernetes | Infra & Cloud | 241 | 30.0% |
| 6 | Machine Learning | ML Fundamentals | 238 | 29.6% |
| 7 | Go | Languages | 237 | 29.5% |
| 8 | Distributed Systems | Practices | 236 | 29.4% |
| 9 | AWS | Infra & Cloud | 217 | 27.0% |
| 10 | TypeScript | Languages | 179 | 22.3% |
| 11 | Statistics | ML Fundamentals | 169 | 21.0% |
| 12 | CI/CD | Practices | 142 | 17.7% |
| 13 | GCP | Infra & Cloud | 139 | 17.3% |
| 14 | Terraform | Infra & Cloud | 132 | 16.4% |
| 15 | SQL | Languages | 132 | 16.4% |
| 16 | React | Frameworks & Libraries | 110 | 13.7% |
| 17 | Data Pipelines | Data Engineering | 110 | 13.7% |
| 18 | Java | Languages | 92 | 11.5% |
| 19 | Azure | Infra & Cloud | 82 | 10.2% |
| 20 | Snowflake / BigQuery | Data Engineering | 75 | 9.3% |
| 21 | Security | Practices | 67 | 8.3% |
| 22 | Evals | LLM & GenAI | 66 | 8.2% |
| 23 | Rust | Languages | 65 | 8.1% |
| 24 | Airflow | Data Engineering | 64 | 8.0% |
| 25 | Spark | Data Engineering | 60 | 7.5% |
| 26 | Kafka | Data Engineering | 56 | 7.0% |
| 27 | Docker | Infra & Cloud | 54 | 6.7% |
| 28 | MCP | LLM & GenAI | 53 | 6.6% |
| 29 | Linux | Infra & Cloud | 50 | 6.2% |
| 30 | AI Safety | LLM & GenAI | 43 | 5.4% |
| 31 | Recommender Systems | ML Fundamentals | 40 | 5.0% |
| 32 | Prompt Engineering | LLM & GenAI | 39 | 4.9% |
| 33 | Databricks | Data Engineering | 38 | 4.7% |
| 34 | PyTorch | Frameworks & Libraries | 38 | 4.7% |
| 35 | A/B Testing | Practices | 34 | 4.2% |
| 36 | MLOps | Practices | 32 | 4.0% |
| 37 | RAG | LLM & GenAI | 31 | 3.9% |
| 38 | Deep Learning | ML Fundamentals | 30 | 3.7% |
| 39 | GPU Clusters | Infra & Cloud | 30 | 3.7% |
| 40 | dbt | Data Engineering | 30 | 3.7% |

</details>

## Movers

Change in share of postings since 2026-11-26, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Kubernetes | +1.27 | | React | -0.47 |
| Snowflake / BigQuery | +0.83 | | dbt | -0.27 |
| Statistics | +0.81 | | MCP | -0.12 |
| Observability | +0.80 | | Fine-tuning | -0.09 |
| Machine Learning | +0.70 | | RAG | -0.08 |
| Data Pipelines | +0.68 | | Embeddings | -0.06 |
| Terraform | +0.68 | | Linux | -0.04 |
| AI Agents | +0.66 | | Vector Databases | -0.03 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,139 | 41.0% |
| swe | 431 | 15.5% |
| other | 388 | 14.0% |
| ops | 241 | 8.7% |
| product | 207 | 7.5% |
| infra | 176 | 6.3% |
| ml-ai | 84 | 3.0% |
| data | 66 | 2.4% |
| research | 46 | 1.7% |

## Disclosed pay, remote engineering roles

535 of 803 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
| Median | $228,950 |
| 75th | $261,460 |
| 90th | $310,000 |

<details><summary>Highest disclosed engineering bands by company</summary>

| Company | Top posted midpoint |
|---|---:|
| Anthropic | $675,000 |
| OpenAI | $455,500 |
| Pinterest | $371,087 |
| Cohere | $362,500 |
| Reddit | $351,000 |
| Harvey | $340,000 |
| Agility Robotics | $329,500 |
| Coinbase | $320,142 |
| Instacart | $312,500 |
| Snorkel AI | $312,500 |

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


<sub>Generated 2026-12-03T09:47:30+00:00 · 8 board(s) unreachable this run</sub>
