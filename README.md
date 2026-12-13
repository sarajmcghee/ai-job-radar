# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-13** — tracking **2,600 open remote roles** across **85 companies** (712 of them engineering roles). 1,563 postings disclose pay. **0 appeared today.**

<sub>Remote-only: 14,116 postings were collected across all locations and 18.4% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 712 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 310 | 43.5% |
| 2 | Observability | Practices | 251 | 35.3% |
| 3 | Go | Languages | 220 | 30.9% |
| 4 | Machine Learning | ML Fundamentals | 216 | 30.3% |
| 5 | Distributed Systems | Practices | 214 | 30.1% |
| 6 | Kubernetes | Infra & Cloud | 214 | 30.1% |
| 7 | AI Agents | LLM & GenAI | 213 | 29.9% |
| 8 | LLMs | LLM & GenAI | 206 | 28.9% |
| 9 | AWS | Infra & Cloud | 187 | 26.3% |
| 10 | TypeScript | Languages | 134 | 18.8% |
| 11 | CI/CD | Practices | 131 | 18.4% |
| 12 | Statistics | ML Fundamentals | 125 | 17.6% |
| 13 | GCP | Infra & Cloud | 123 | 17.3% |
| 14 | Terraform | Infra & Cloud | 119 | 16.7% |
| 15 | SQL | Languages | 114 | 16.0% |
| 16 | Data Pipelines | Data Engineering | 98 | 13.8% |
| 17 | Java | Languages | 85 | 11.9% |
| 18 | React | Frameworks & Libraries | 80 | 11.2% |
| 19 | Snowflake / BigQuery | Data Engineering | 66 | 9.3% |
| 20 | Airflow | Data Engineering | 65 | 9.1% |
| 21 | Rust | Languages | 62 | 8.7% |
| 22 | Evals | LLM & GenAI | 60 | 8.4% |
| 23 | Spark | Data Engineering | 58 | 8.1% |
| 24 | Azure | Infra & Cloud | 58 | 8.1% |
| 25 | Security | Practices | 58 | 8.1% |
| 26 | Kafka | Data Engineering | 57 | 8.0% |
| 27 | Docker | Infra & Cloud | 50 | 7.0% |
| 28 | MCP | LLM & GenAI | 49 | 6.9% |
| 29 | Linux | Infra & Cloud | 49 | 6.9% |
| 30 | AI Safety | LLM & GenAI | 43 | 6.0% |
| 31 | Databricks | Data Engineering | 36 | 5.1% |
| 32 | PyTorch | Frameworks & Libraries | 36 | 5.1% |
| 33 | Recommender Systems | ML Fundamentals | 36 | 5.1% |
| 34 | dbt | Data Engineering | 32 | 4.5% |
| 35 | Prompt Engineering | LLM & GenAI | 30 | 4.2% |
| 36 | Multimodal | LLM & GenAI | 29 | 4.1% |
| 37 | MLOps | Practices | 28 | 3.9% |
| 38 | Embeddings | LLM & GenAI | 27 | 3.8% |
| 39 | RAG | LLM & GenAI | 26 | 3.7% |
| 40 | Deep Learning | ML Fundamentals | 25 | 3.5% |

</details>

## Movers

Change in share of postings since 2026-12-06, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Machine Learning | +0.20 | | Observability | -1.78 |
| Embeddings | +0.17 | | TypeScript | -1.36 |
| Docker | +0.13 | | AWS | -1.15 |
| Scala | +0.12 | | Statistics | -1.12 |
| Vector Databases | +0.12 | | Azure | -1.08 |
| AI Safety | +0.11 | | GCP | -0.89 |
| LangChain | +0.10 | | LLMs | -0.69 |
| Databricks | +0.06 | | React | -0.66 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,078 | 41.5% |
| other | 377 | 14.5% |
| swe | 361 | 13.9% |
| ops | 238 | 9.2% |
| product | 195 | 7.5% |
| infra | 176 | 6.8% |
| ml-ai | 84 | 3.2% |
| data | 58 | 2.2% |
| research | 33 | 1.3% |

## Disclosed pay, remote engineering roles

484 of 712 engineering postings (68%) publish a salary range. Figures are the midpoint of the posted band.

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


<sub>Generated 2026-12-13T23:28:34+00:00 · 10 board(s) unreachable this run</sub>
