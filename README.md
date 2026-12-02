# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-02** — tracking **2,776 open remote roles** across **85 companies** (787 of them engineering roles). 1,680 postings disclose pay. **51 appeared today.**

<sub>Remote-only: 14,213 postings were collected across all locations and 19.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 787 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 354 | 45.0% |
| 2 | Observability | Practices | 271 | 34.4% |
| 3 | AI Agents | LLM & GenAI | 250 | 31.8% |
| 4 | LLMs | LLM & GenAI | 242 | 30.7% |
| 5 | Distributed Systems | Practices | 233 | 29.6% |
| 6 | Machine Learning | ML Fundamentals | 230 | 29.2% |
| 7 | Go | Languages | 229 | 29.1% |
| 8 | Kubernetes | Infra & Cloud | 217 | 27.6% |
| 9 | AWS | Infra & Cloud | 206 | 26.2% |
| 10 | TypeScript | Languages | 178 | 22.6% |
| 11 | Statistics | ML Fundamentals | 154 | 19.6% |
| 12 | CI/CD | Practices | 142 | 18.0% |
| 13 | GCP | Infra & Cloud | 126 | 16.0% |
| 14 | SQL | Languages | 124 | 15.8% |
| 15 | Terraform | Infra & Cloud | 119 | 15.1% |
| 16 | React | Frameworks & Libraries | 110 | 14.0% |
| 17 | Data Pipelines | Data Engineering | 103 | 13.1% |
| 18 | Java | Languages | 93 | 11.8% |
| 19 | Azure | Infra & Cloud | 69 | 8.8% |
| 20 | Snowflake / BigQuery | Data Engineering | 69 | 8.8% |
| 21 | Security | Practices | 67 | 8.5% |
| 22 | Evals | LLM & GenAI | 67 | 8.5% |
| 23 | Rust | Languages | 65 | 8.3% |
| 24 | Airflow | Data Engineering | 61 | 7.8% |
| 25 | Spark | Data Engineering | 56 | 7.1% |
| 26 | MCP | LLM & GenAI | 55 | 7.0% |
| 27 | Kafka | Data Engineering | 53 | 6.7% |
| 28 | Docker | Infra & Cloud | 46 | 5.8% |
| 29 | Linux | Infra & Cloud | 45 | 5.7% |
| 30 | AI Safety | LLM & GenAI | 42 | 5.3% |
| 31 | Recommender Systems | ML Fundamentals | 39 | 5.0% |
| 32 | PyTorch | Frameworks & Libraries | 37 | 4.7% |
| 33 | Databricks | Data Engineering | 35 | 4.4% |
| 34 | MLOps | Practices | 32 | 4.1% |
| 35 | Deep Learning | ML Fundamentals | 31 | 3.9% |
| 36 | GPU Clusters | Infra & Cloud | 31 | 3.9% |
| 37 | RAG | LLM & GenAI | 30 | 3.8% |
| 38 | Multimodal | LLM & GenAI | 29 | 3.7% |
| 39 | dbt | Data Engineering | 29 | 3.7% |
| 40 | A/B Testing | Practices | 28 | 3.6% |

</details>

## Movers

Change in share of postings since 2026-11-25, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Python | +0.75 | | React | -0.29 |
| Snowflake / BigQuery | +0.55 | | TypeScript | -0.06 |
| AI Agents | +0.50 | | Embeddings | -0.06 |
| Machine Learning | +0.42 | | Kafka | -0.06 |
| AWS | +0.38 | | Fine-tuning | -0.05 |
| Terraform | +0.33 | | PyTorch | -0.05 |
| Go | +0.32 | | Prompt Engineering | -0.05 |
| Distributed Systems | +0.31 | | LangChain | -0.04 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,135 | 40.9% |
| swe | 423 | 15.2% |
| other | 396 | 14.3% |
| ops | 251 | 9.0% |
| product | 207 | 7.5% |
| infra | 175 | 6.3% |
| ml-ai | 76 | 2.7% |
| data | 66 | 2.4% |
| research | 47 | 1.7% |

## Disclosed pay, remote engineering roles

538 of 787 engineering postings (68%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $201,500 |
| Median | $228,950 |
| 75th | $261,100 |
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


<sub>Generated 2026-12-02T05:22:22+00:00 · 8 board(s) unreachable this run</sub>
