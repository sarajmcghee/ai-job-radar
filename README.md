# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-11** — tracking **2,611 open remote roles** across **85 companies** (723 of them engineering roles). 1,583 postings disclose pay. **60 appeared today.**

<sub>Remote-only: 14,062 postings were collected across all locations and 18.6% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 723 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 316 | 43.7% |
| 2 | Observability | Practices | 257 | 35.5% |
| 3 | Go | Languages | 227 | 31.4% |
| 4 | Kubernetes | Infra & Cloud | 222 | 30.7% |
| 5 | Distributed Systems | Practices | 218 | 30.2% |
| 6 | Machine Learning | ML Fundamentals | 217 | 30.0% |
| 7 | AI Agents | LLM & GenAI | 215 | 29.7% |
| 8 | LLMs | LLM & GenAI | 212 | 29.3% |
| 9 | AWS | Infra & Cloud | 194 | 26.8% |
| 10 | TypeScript | Languages | 141 | 19.5% |
| 11 | CI/CD | Practices | 138 | 19.1% |
| 12 | GCP | Infra & Cloud | 128 | 17.7% |
| 13 | Statistics | ML Fundamentals | 125 | 17.3% |
| 14 | Terraform | Infra & Cloud | 122 | 16.9% |
| 15 | SQL | Languages | 118 | 16.3% |
| 16 | Data Pipelines | Data Engineering | 99 | 13.7% |
| 17 | React | Frameworks & Libraries | 86 | 11.9% |
| 18 | Java | Languages | 85 | 11.8% |
| 19 | Snowflake / BigQuery | Data Engineering | 68 | 9.4% |
| 20 | Airflow | Data Engineering | 67 | 9.3% |
| 21 | Rust | Languages | 62 | 8.6% |
| 22 | Security | Practices | 62 | 8.6% |
| 23 | Evals | LLM & GenAI | 61 | 8.4% |
| 24 | Azure | Infra & Cloud | 60 | 8.3% |
| 25 | Spark | Data Engineering | 59 | 8.2% |
| 26 | Kafka | Data Engineering | 57 | 7.9% |
| 27 | Docker | Infra & Cloud | 51 | 7.1% |
| 28 | Linux | Infra & Cloud | 50 | 6.9% |
| 29 | MCP | LLM & GenAI | 49 | 6.8% |
| 30 | AI Safety | LLM & GenAI | 44 | 6.1% |
| 31 | Databricks | Data Engineering | 36 | 5.0% |
| 32 | Recommender Systems | ML Fundamentals | 35 | 4.8% |
| 33 | PyTorch | Frameworks & Libraries | 34 | 4.7% |
| 34 | dbt | Data Engineering | 31 | 4.3% |
| 35 | Prompt Engineering | LLM & GenAI | 30 | 4.1% |
| 36 | Multimodal | LLM & GenAI | 29 | 4.0% |
| 37 | MLOps | Practices | 28 | 3.9% |
| 38 | RAG | LLM & GenAI | 27 | 3.7% |
| 39 | Embeddings | LLM & GenAI | 26 | 3.6% |
| 40 | Deep Learning | ML Fundamentals | 25 | 3.5% |

</details>

## Movers

Change in share of postings since 2026-12-04, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Go | +0.30 | | Azure | -1.32 |
| AI Safety | +0.20 | | Statistics | -1.21 |
| Scala | +0.17 | | Observability | -1.13 |
| CI/CD | +0.16 | | TypeScript | -1.07 |
| Snowflake / BigQuery | +0.16 | | AWS | -1.07 |
| LangChain | +0.15 | | GCP | -0.83 |
| Embeddings | +0.14 | | AI Agents | -0.73 |
| Airflow | +0.13 | | React | -0.39 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,073 | 41.1% |
| other | 381 | 14.6% |
| swe | 369 | 14.1% |
| ops | 240 | 9.2% |
| product | 194 | 7.4% |
| infra | 178 | 6.8% |
| ml-ai | 85 | 3.3% |
| data | 57 | 2.2% |
| research | 34 | 1.3% |

## Disclosed pay, remote engineering roles

488 of 723 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $201,500 |
| Median | $228,950 |
| 75th | $260,450 |
| 90th | $310,000 |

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


<sub>Generated 2026-12-11T01:04:38+00:00 · 10 board(s) unreachable this run</sub>
