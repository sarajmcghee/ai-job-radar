# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-07** — tracking **2,599 open remote roles** across **85 companies** (731 of them engineering roles). 1,559 postings disclose pay. **25 appeared today.**

<sub>Remote-only: 14,042 postings were collected across all locations and 18.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 731 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 317 | 43.4% |
| 2 | Observability | Practices | 261 | 35.7% |
| 3 | Distributed Systems | Practices | 226 | 30.9% |
| 4 | Go | Languages | 224 | 30.6% |
| 5 | Kubernetes | Infra & Cloud | 223 | 30.5% |
| 6 | AI Agents | LLM & GenAI | 219 | 30.0% |
| 7 | LLMs | LLM & GenAI | 216 | 29.5% |
| 8 | Machine Learning | ML Fundamentals | 213 | 29.1% |
| 9 | AWS | Infra & Cloud | 198 | 27.1% |
| 10 | TypeScript | Languages | 146 | 20.0% |
| 11 | Statistics | ML Fundamentals | 142 | 19.4% |
| 12 | CI/CD | Practices | 134 | 18.3% |
| 13 | GCP | Infra & Cloud | 132 | 18.1% |
| 14 | Terraform | Infra & Cloud | 124 | 17.0% |
| 15 | SQL | Languages | 119 | 16.3% |
| 16 | Data Pipelines | Data Engineering | 97 | 13.3% |
| 17 | React | Frameworks & Libraries | 90 | 12.3% |
| 18 | Java | Languages | 88 | 12.0% |
| 19 | Azure | Infra & Cloud | 69 | 9.4% |
| 20 | Snowflake / BigQuery | Data Engineering | 68 | 9.3% |
| 21 | Airflow | Data Engineering | 65 | 8.9% |
| 22 | Security | Practices | 63 | 8.6% |
| 23 | Rust | Languages | 61 | 8.3% |
| 24 | Evals | LLM & GenAI | 58 | 7.9% |
| 25 | Spark | Data Engineering | 57 | 7.8% |
| 26 | Kafka | Data Engineering | 55 | 7.5% |
| 27 | Linux | Infra & Cloud | 50 | 6.8% |
| 28 | Docker | Infra & Cloud | 47 | 6.4% |
| 29 | MCP | LLM & GenAI | 46 | 6.3% |
| 30 | AI Safety | LLM & GenAI | 40 | 5.5% |
| 31 | Databricks | Data Engineering | 38 | 5.2% |
| 32 | PyTorch | Frameworks & Libraries | 36 | 4.9% |
| 33 | Recommender Systems | ML Fundamentals | 36 | 4.9% |
| 34 | Prompt Engineering | LLM & GenAI | 33 | 4.5% |
| 35 | MLOps | Practices | 31 | 4.2% |
| 36 | Multimodal | LLM & GenAI | 28 | 3.8% |
| 37 | dbt | Data Engineering | 28 | 3.8% |
| 38 | Deep Learning | ML Fundamentals | 27 | 3.7% |
| 39 | RAG | LLM & GenAI | 27 | 3.7% |
| 40 | GPU Clusters | Infra & Cloud | 27 | 3.7% |

</details>

## Movers

Change in share of postings since 2026-11-30, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Kubernetes | +1.29 | | TypeScript | -0.94 |
| Snowflake / BigQuery | +0.97 | | React | -0.67 |
| SQL | +0.88 | | LLMs | -0.31 |
| Terraform | +0.69 | | AI Agents | -0.25 |
| Spark | +0.58 | | Azure | -0.24 |
| Distributed Systems | +0.55 | | Observability | -0.22 |
| Databricks | +0.53 | | Evals | -0.20 |
| Machine Learning | +0.52 | | MCP | -0.19 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,059 | 40.7% |
| swe | 388 | 14.9% |
| other | 380 | 14.6% |
| ops | 232 | 8.9% |
| product | 197 | 7.6% |
| infra | 171 | 6.6% |
| ml-ai | 73 | 2.8% |
| data | 62 | 2.4% |
| research | 37 | 1.4% |

## Disclosed pay, remote engineering roles

493 of 731 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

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


<sub>Generated 2026-12-07T21:23:13+00:00 · 10 board(s) unreachable this run</sub>
