# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-16** — tracking **2,595 open remote roles** across **85 companies** (705 of them engineering roles). 1,523 postings disclose pay. **21 appeared today.**

<sub>Remote-only: 14,038 postings were collected across all locations and 18.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 705 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 308 | 43.7% |
| 2 | Observability | Practices | 249 | 35.3% |
| 3 | Machine Learning | ML Fundamentals | 221 | 31.3% |
| 4 | Go | Languages | 218 | 30.9% |
| 5 | Kubernetes | Infra & Cloud | 213 | 30.2% |
| 6 | AI Agents | LLM & GenAI | 211 | 29.9% |
| 7 | Distributed Systems | Practices | 208 | 29.5% |
| 8 | LLMs | LLM & GenAI | 203 | 28.8% |
| 9 | AWS | Infra & Cloud | 187 | 26.5% |
| 10 | TypeScript | Languages | 135 | 19.1% |
| 11 | Statistics | ML Fundamentals | 130 | 18.4% |
| 12 | CI/CD | Practices | 130 | 18.4% |
| 13 | GCP | Infra & Cloud | 127 | 18.0% |
| 14 | Terraform | Infra & Cloud | 117 | 16.6% |
| 15 | SQL | Languages | 106 | 15.0% |
| 16 | Data Pipelines | Data Engineering | 95 | 13.5% |
| 17 | Java | Languages | 83 | 11.8% |
| 18 | React | Frameworks & Libraries | 80 | 11.3% |
| 19 | Snowflake / BigQuery | Data Engineering | 67 | 9.5% |
| 20 | Airflow | Data Engineering | 66 | 9.4% |
| 21 | Evals | LLM & GenAI | 62 | 8.8% |
| 22 | Rust | Languages | 60 | 8.5% |
| 23 | Kafka | Data Engineering | 57 | 8.1% |
| 24 | Security | Practices | 57 | 8.1% |
| 25 | Spark | Data Engineering | 56 | 7.9% |
| 26 | Azure | Infra & Cloud | 56 | 7.9% |
| 27 | MCP | LLM & GenAI | 48 | 6.8% |
| 28 | Docker | Infra & Cloud | 47 | 6.7% |
| 29 | Linux | Infra & Cloud | 46 | 6.5% |
| 30 | PyTorch | Frameworks & Libraries | 44 | 6.2% |
| 31 | AI Safety | LLM & GenAI | 43 | 6.1% |
| 32 | Recommender Systems | ML Fundamentals | 40 | 5.7% |
| 33 | Multimodal | LLM & GenAI | 36 | 5.1% |
| 34 | Databricks | Data Engineering | 35 | 5.0% |
| 35 | MLOps | Practices | 31 | 4.4% |
| 36 | Embeddings | LLM & GenAI | 31 | 4.4% |
| 37 | Fine-tuning | LLM & GenAI | 30 | 4.3% |
| 38 | Prompt Engineering | LLM & GenAI | 29 | 4.1% |
| 39 | RAG | LLM & GenAI | 29 | 4.1% |
| 40 | dbt | Data Engineering | 29 | 4.1% |

</details>

## Movers

Change in share of postings since 2026-12-09, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| AI Agents | +0.60 | | Spark | -0.49 |
| Fine-tuning | +0.51 | | Databricks | -0.45 |
| PyTorch | +0.39 | | Distributed Systems | -0.45 |
| Machine Learning | +0.37 | | Linux | -0.38 |
| RAG | +0.35 | | Go | -0.37 |
| Observability | +0.29 | | Python | -0.36 |
| TensorFlow | +0.27 | | Security | -0.30 |
| Multimodal | +0.24 | | SQL | -0.29 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,088 | 41.9% |
| other | 371 | 14.3% |
| swe | 355 | 13.7% |
| ops | 236 | 9.1% |
| product | 195 | 7.5% |
| infra | 174 | 6.7% |
| ml-ai | 91 | 3.5% |
| data | 53 | 2.0% |
| research | 32 | 1.2% |

## Disclosed pay, remote engineering roles

472 of 705 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $201,500 |
| Median | $228,950 |
| 75th | $265,500 |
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


<sub>Generated 2026-12-16T18:40:21+00:00 · 10 board(s) unreachable this run</sub>
