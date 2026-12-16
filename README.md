# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-16** — tracking **2,591 open remote roles** across **85 companies** (704 of them engineering roles). 1,524 postings disclose pay. **66 appeared today.**

<sub>Remote-only: 14,033 postings were collected across all locations and 18.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 704 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 307 | 43.6% |
| 2 | Observability | Practices | 249 | 35.4% |
| 3 | Machine Learning | ML Fundamentals | 218 | 31.0% |
| 4 | Go | Languages | 218 | 31.0% |
| 5 | Kubernetes | Infra & Cloud | 215 | 30.5% |
| 6 | Distributed Systems | Practices | 208 | 29.5% |
| 7 | AI Agents | LLM & GenAI | 208 | 29.5% |
| 8 | LLMs | LLM & GenAI | 201 | 28.6% |
| 9 | AWS | Infra & Cloud | 188 | 26.7% |
| 10 | TypeScript | Languages | 135 | 19.2% |
| 11 | CI/CD | Practices | 130 | 18.5% |
| 12 | Statistics | ML Fundamentals | 128 | 18.2% |
| 13 | GCP | Infra & Cloud | 125 | 17.8% |
| 14 | Terraform | Infra & Cloud | 118 | 16.8% |
| 15 | SQL | Languages | 106 | 15.1% |
| 16 | Data Pipelines | Data Engineering | 96 | 13.6% |
| 17 | Java | Languages | 84 | 11.9% |
| 18 | React | Frameworks & Libraries | 79 | 11.2% |
| 19 | Airflow | Data Engineering | 65 | 9.2% |
| 20 | Snowflake / BigQuery | Data Engineering | 65 | 9.2% |
| 21 | Evals | LLM & GenAI | 62 | 8.8% |
| 22 | Rust | Languages | 61 | 8.7% |
| 23 | Security | Practices | 57 | 8.1% |
| 24 | Spark | Data Engineering | 56 | 8.0% |
| 25 | Azure | Infra & Cloud | 56 | 8.0% |
| 26 | Kafka | Data Engineering | 55 | 7.8% |
| 27 | Docker | Infra & Cloud | 49 | 7.0% |
| 28 | MCP | LLM & GenAI | 48 | 6.8% |
| 29 | Linux | Infra & Cloud | 46 | 6.5% |
| 30 | AI Safety | LLM & GenAI | 43 | 6.1% |
| 31 | PyTorch | Frameworks & Libraries | 42 | 6.0% |
| 32 | Databricks | Data Engineering | 37 | 5.3% |
| 33 | Recommender Systems | ML Fundamentals | 37 | 5.3% |
| 34 | Multimodal | LLM & GenAI | 34 | 4.8% |
| 35 | MLOps | Practices | 29 | 4.1% |
| 36 | Prompt Engineering | LLM & GenAI | 29 | 4.1% |
| 37 | Embeddings | LLM & GenAI | 29 | 4.1% |
| 38 | Fine-tuning | LLM & GenAI | 28 | 4.0% |
| 39 | dbt | Data Engineering | 28 | 4.0% |
| 40 | RAG | LLM & GenAI | 27 | 3.8% |

</details>

## Movers

Change in share of postings since 2026-12-09, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Fine-tuning | +0.43 | | Spark | -0.49 |
| AI Agents | +0.39 | | Distributed Systems | -0.39 |
| PyTorch | +0.31 | | Linux | -0.37 |
| RAG | +0.28 | | Databricks | -0.37 |
| Observability | +0.24 | | SQL | -0.35 |
| Machine Learning | +0.24 | | Go | -0.35 |
| Evals | +0.21 | | AWS | -0.30 |
| TensorFlow | +0.19 | | Security | -0.29 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,087 | 42.0% |
| other | 371 | 14.3% |
| swe | 357 | 13.8% |
| ops | 235 | 9.1% |
| product | 194 | 7.5% |
| infra | 174 | 6.7% |
| ml-ai | 89 | 3.4% |
| data | 52 | 2.0% |
| research | 32 | 1.2% |

## Disclosed pay, remote engineering roles

472 of 704 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $199,500 |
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


<sub>Generated 2026-12-16T03:27:05+00:00 · 10 board(s) unreachable this run</sub>
