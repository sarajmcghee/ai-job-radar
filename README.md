# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-06** — tracking **2,696 open remote roles** across **86 companies** (769 of them engineering roles). 1,631 postings disclose pay. **0 appeared today.**

<sub>Remote-only: 14,141 postings were collected across all locations and 19.1% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 769 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 329 | 42.8% |
| 2 | Observability | Practices | 277 | 36.0% |
| 3 | AI Agents | LLM & GenAI | 236 | 30.7% |
| 4 | Distributed Systems | Practices | 234 | 30.4% |
| 5 | LLMs | LLM & GenAI | 231 | 30.0% |
| 6 | Go | Languages | 230 | 29.9% |
| 7 | Kubernetes | Infra & Cloud | 227 | 29.5% |
| 8 | Machine Learning | ML Fundamentals | 224 | 29.1% |
| 9 | AWS | Infra & Cloud | 207 | 26.9% |
| 10 | TypeScript | Languages | 169 | 22.0% |
| 11 | Statistics | ML Fundamentals | 151 | 19.6% |
| 12 | CI/CD | Practices | 140 | 18.2% |
| 13 | GCP | Infra & Cloud | 136 | 17.7% |
| 14 | Terraform | Infra & Cloud | 128 | 16.6% |
| 15 | SQL | Languages | 124 | 16.1% |
| 16 | Data Pipelines | Data Engineering | 102 | 13.3% |
| 17 | React | Frameworks & Libraries | 102 | 13.3% |
| 18 | Java | Languages | 91 | 11.8% |
| 19 | Azure | Infra & Cloud | 73 | 9.5% |
| 20 | Snowflake / BigQuery | Data Engineering | 71 | 9.2% |
| 21 | Airflow | Data Engineering | 67 | 8.7% |
| 22 | Security | Practices | 64 | 8.3% |
| 23 | Rust | Languages | 63 | 8.2% |
| 24 | Evals | LLM & GenAI | 62 | 8.1% |
| 25 | Spark | Data Engineering | 58 | 7.5% |
| 26 | Kafka | Data Engineering | 55 | 7.2% |
| 27 | Linux | Infra & Cloud | 52 | 6.8% |
| 28 | MCP | LLM & GenAI | 51 | 6.6% |
| 29 | Docker | Infra & Cloud | 48 | 6.2% |
| 30 | AI Safety | LLM & GenAI | 42 | 5.5% |
| 31 | Databricks | Data Engineering | 38 | 4.9% |
| 32 | Recommender Systems | ML Fundamentals | 38 | 4.9% |
| 33 | PyTorch | Frameworks & Libraries | 37 | 4.8% |
| 34 | Prompt Engineering | LLM & GenAI | 34 | 4.4% |
| 35 | dbt | Data Engineering | 32 | 4.2% |
| 36 | MLOps | Practices | 31 | 4.0% |
| 37 | RAG | LLM & GenAI | 30 | 3.9% |
| 38 | Multimodal | LLM & GenAI | 28 | 3.6% |
| 39 | GPU Clusters | Infra & Cloud | 28 | 3.6% |
| 40 | Deep Learning | ML Fundamentals | 27 | 3.5% |

</details>

## Movers

Change in share of postings since 2026-11-29, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Observability | +1.24 | | React | -0.61 |
| Kubernetes | +1.22 | | TypeScript | -0.19 |
| Snowflake / BigQuery | +1.02 | | Evals | -0.12 |
| SQL | +0.75 | | Security | -0.11 |
| Terraform | +0.74 | | MCP | -0.11 |
| Machine Learning | +0.66 | | dbt | -0.10 |
| Data Pipelines | +0.61 | | Deep Learning | -0.09 |
| Distributed Systems | +0.60 | | Fine-tuning | -0.07 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,103 | 40.9% |
| swe | 412 | 15.3% |
| other | 389 | 14.4% |
| ops | 234 | 8.7% |
| product | 201 | 7.5% |
| infra | 176 | 6.5% |
| ml-ai | 73 | 2.7% |
| data | 66 | 2.4% |
| research | 42 | 1.6% |

## Disclosed pay, remote engineering roles

523 of 769 engineering postings (68%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
| Median | $228,950 |
| 75th | $260,450 |
| 90th | $306,000 |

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


<sub>Generated 2026-12-06T16:48:12+00:00 · 9 board(s) unreachable this run</sub>
