# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-09** — tracking **2,599 open remote roles** across **85 companies** (726 of them engineering roles). 1,570 postings disclose pay. **63 appeared today.**

<sub>Remote-only: 14,031 postings were collected across all locations and 18.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 726 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 314 | 43.3% |
| 2 | Observability | Practices | 258 | 35.5% |
| 3 | Go | Languages | 227 | 31.3% |
| 4 | Kubernetes | Infra & Cloud | 223 | 30.7% |
| 5 | Distributed Systems | Practices | 221 | 30.4% |
| 6 | Machine Learning | ML Fundamentals | 216 | 29.8% |
| 7 | AI Agents | LLM & GenAI | 215 | 29.6% |
| 8 | LLMs | LLM & GenAI | 210 | 28.9% |
| 9 | AWS | Infra & Cloud | 197 | 27.1% |
| 10 | TypeScript | Languages | 141 | 19.4% |
| 11 | CI/CD | Practices | 137 | 18.9% |
| 12 | GCP | Infra & Cloud | 129 | 17.8% |
| 13 | Statistics | ML Fundamentals | 127 | 17.5% |
| 14 | Terraform | Infra & Cloud | 125 | 17.2% |
| 15 | SQL | Languages | 115 | 15.8% |
| 16 | Data Pipelines | Data Engineering | 97 | 13.4% |
| 17 | Java | Languages | 87 | 12.0% |
| 18 | React | Frameworks & Libraries | 85 | 11.7% |
| 19 | Airflow | Data Engineering | 67 | 9.2% |
| 20 | Snowflake / BigQuery | Data Engineering | 66 | 9.1% |
| 21 | Azure | Infra & Cloud | 62 | 8.5% |
| 22 | Rust | Languages | 61 | 8.4% |
| 23 | Evals | LLM & GenAI | 61 | 8.4% |
| 24 | Security | Practices | 61 | 8.4% |
| 25 | Spark | Data Engineering | 59 | 8.1% |
| 26 | Kafka | Data Engineering | 58 | 8.0% |
| 27 | Docker | Infra & Cloud | 52 | 7.2% |
| 28 | Linux | Infra & Cloud | 50 | 6.9% |
| 29 | MCP | LLM & GenAI | 48 | 6.6% |
| 30 | AI Safety | LLM & GenAI | 44 | 6.1% |
| 31 | Recommender Systems | ML Fundamentals | 36 | 5.0% |
| 32 | Databricks | Data Engineering | 35 | 4.8% |
| 33 | PyTorch | Frameworks & Libraries | 34 | 4.7% |
| 34 | Multimodal | LLM & GenAI | 29 | 4.0% |
| 35 | Prompt Engineering | LLM & GenAI | 29 | 4.0% |
| 36 | dbt | Data Engineering | 29 | 4.0% |
| 37 | MLOps | Practices | 28 | 3.9% |
| 38 | Deep Learning | ML Fundamentals | 25 | 3.4% |
| 39 | RAG | LLM & GenAI | 25 | 3.4% |
| 40 | GPU Clusters | Infra & Cloud | 25 | 3.4% |

</details>

## Movers

Change in share of postings since 2026-12-02, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Kubernetes | +0.89 | | TypeScript | -1.21 |
| Snowflake / BigQuery | +0.63 | | Azure | -0.84 |
| Spark | +0.54 | | Statistics | -0.71 |
| Terraform | +0.48 | | React | -0.68 |
| Go | +0.45 | | AWS | -0.63 |
| Databricks | +0.44 | | Observability | -0.59 |
| Airflow | +0.38 | | AI Agents | -0.58 |
| AI Safety | +0.31 | | Python | -0.46 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,052 | 40.5% |
| other | 387 | 14.9% |
| swe | 373 | 14.4% |
| ops | 241 | 9.3% |
| product | 193 | 7.4% |
| infra | 178 | 6.8% |
| ml-ai | 83 | 3.2% |
| data | 57 | 2.2% |
| research | 35 | 1.3% |

## Disclosed pay, remote engineering roles

490 of 726 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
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


<sub>Generated 2026-12-09T23:03:26+00:00 · 10 board(s) unreachable this run</sub>
