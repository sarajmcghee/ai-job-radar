# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-17** — tracking **2,583 open remote roles** across **85 companies** (699 of them engineering roles). 1,511 postings disclose pay. **26 appeared today.**

<sub>Remote-only: 14,071 postings were collected across all locations and 18.4% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 699 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 316 | 45.2% |
| 2 | Observability | Practices | 246 | 35.2% |
| 3 | Machine Learning | ML Fundamentals | 219 | 31.3% |
| 4 | Go | Languages | 218 | 31.2% |
| 5 | AI Agents | LLM & GenAI | 209 | 29.9% |
| 6 | LLMs | LLM & GenAI | 208 | 29.8% |
| 7 | Kubernetes | Infra & Cloud | 205 | 29.3% |
| 8 | Distributed Systems | Practices | 203 | 29.0% |
| 9 | AWS | Infra & Cloud | 177 | 25.3% |
| 10 | CI/CD | Practices | 132 | 18.9% |
| 11 | TypeScript | Languages | 132 | 18.9% |
| 12 | Statistics | ML Fundamentals | 129 | 18.5% |
| 13 | GCP | Infra & Cloud | 117 | 16.7% |
| 14 | SQL | Languages | 107 | 15.3% |
| 15 | Terraform | Infra & Cloud | 107 | 15.3% |
| 16 | Data Pipelines | Data Engineering | 95 | 13.6% |
| 17 | Java | Languages | 83 | 11.9% |
| 18 | React | Frameworks & Libraries | 79 | 11.3% |
| 19 | Airflow | Data Engineering | 67 | 9.6% |
| 20 | Snowflake / BigQuery | Data Engineering | 67 | 9.6% |
| 21 | Evals | LLM & GenAI | 61 | 8.7% |
| 22 | Rust | Languages | 60 | 8.6% |
| 23 | Kafka | Data Engineering | 57 | 8.2% |
| 24 | Spark | Data Engineering | 56 | 8.0% |
| 25 | Security | Practices | 56 | 8.0% |
| 26 | PyTorch | Frameworks & Libraries | 49 | 7.0% |
| 27 | MCP | LLM & GenAI | 46 | 6.6% |
| 28 | Azure | Infra & Cloud | 44 | 6.3% |
| 29 | Linux | Infra & Cloud | 43 | 6.2% |
| 30 | Docker | Infra & Cloud | 43 | 6.2% |
| 31 | AI Safety | LLM & GenAI | 42 | 6.0% |
| 32 | Recommender Systems | ML Fundamentals | 38 | 5.4% |
| 33 | Fine-tuning | LLM & GenAI | 37 | 5.3% |
| 34 | Databricks | Data Engineering | 35 | 5.0% |
| 35 | Multimodal | LLM & GenAI | 34 | 4.9% |
| 36 | MLOps | Practices | 31 | 4.4% |
| 37 | GPU Clusters | Infra & Cloud | 31 | 4.4% |
| 38 | dbt | Data Engineering | 30 | 4.3% |
| 39 | Embeddings | LLM & GenAI | 30 | 4.3% |
| 40 | RAG | LLM & GenAI | 29 | 4.1% |

</details>

## Movers

Change in share of postings since 2026-12-09, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Fine-tuning | +0.82 | | Azure | -0.65 |
| AI Agents | +0.60 | | Distributed Systems | -0.63 |
| PyTorch | +0.59 | | Terraform | -0.58 |
| Machine Learning | +0.49 | | AWS | -0.57 |
| RAG | +0.36 | | Linux | -0.48 |
| Observability | +0.30 | | Databricks | -0.47 |
| Reinforcement Learning | +0.28 | | GCP | -0.44 |
| Evals | +0.22 | | Spark | -0.43 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,083 | 41.9% |
| other | 371 | 14.4% |
| swe | 356 | 13.8% |
| ops | 233 | 9.0% |
| product | 197 | 7.6% |
| infra | 169 | 6.5% |
| ml-ai | 89 | 3.4% |
| data | 53 | 2.1% |
| research | 32 | 1.2% |

## Disclosed pay, remote engineering roles

466 of 699 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $201,500 |
| Median | $228,950 |
| 75th | $263,000 |
| 90th | $312,500 |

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


<sub>Generated 2026-12-17T14:51:55+00:00 · 10 board(s) unreachable this run</sub>
