# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-15** — tracking **2,575 open remote roles** across **85 companies** (702 of them engineering roles). 1,535 postings disclose pay. **49 appeared today.**

<sub>Remote-only: 14,053 postings were collected across all locations and 18.3% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 702 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 305 | 43.4% |
| 2 | Observability | Practices | 250 | 35.6% |
| 3 | Machine Learning | ML Fundamentals | 216 | 30.8% |
| 4 | Go | Languages | 216 | 30.8% |
| 5 | Distributed Systems | Practices | 208 | 29.6% |
| 6 | Kubernetes | Infra & Cloud | 208 | 29.6% |
| 7 | AI Agents | LLM & GenAI | 205 | 29.2% |
| 8 | LLMs | LLM & GenAI | 201 | 28.6% |
| 9 | AWS | Infra & Cloud | 184 | 26.2% |
| 10 | TypeScript | Languages | 134 | 19.1% |
| 11 | Statistics | ML Fundamentals | 129 | 18.4% |
| 12 | CI/CD | Practices | 129 | 18.4% |
| 13 | GCP | Infra & Cloud | 121 | 17.2% |
| 14 | Terraform | Infra & Cloud | 117 | 16.7% |
| 15 | SQL | Languages | 112 | 16.0% |
| 16 | Data Pipelines | Data Engineering | 96 | 13.7% |
| 17 | Java | Languages | 84 | 12.0% |
| 18 | React | Frameworks & Libraries | 79 | 11.3% |
| 19 | Snowflake / BigQuery | Data Engineering | 65 | 9.3% |
| 20 | Airflow | Data Engineering | 63 | 9.0% |
| 21 | Rust | Languages | 60 | 8.5% |
| 22 | Evals | LLM & GenAI | 59 | 8.4% |
| 23 | Security | Practices | 57 | 8.1% |
| 24 | Spark | Data Engineering | 55 | 7.8% |
| 25 | Azure | Infra & Cloud | 55 | 7.8% |
| 26 | Kafka | Data Engineering | 54 | 7.7% |
| 27 | MCP | LLM & GenAI | 49 | 7.0% |
| 28 | Docker | Infra & Cloud | 47 | 6.7% |
| 29 | Linux | Infra & Cloud | 46 | 6.6% |
| 30 | AI Safety | LLM & GenAI | 43 | 6.1% |
| 31 | PyTorch | Frameworks & Libraries | 36 | 5.1% |
| 32 | Databricks | Data Engineering | 35 | 5.0% |
| 33 | Recommender Systems | ML Fundamentals | 35 | 5.0% |
| 34 | Multimodal | LLM & GenAI | 32 | 4.6% |
| 35 | Prompt Engineering | LLM & GenAI | 29 | 4.1% |
| 36 | dbt | Data Engineering | 29 | 4.1% |
| 37 | Embeddings | LLM & GenAI | 29 | 4.1% |
| 38 | MLOps | Practices | 27 | 3.8% |
| 39 | RAG | LLM & GenAI | 27 | 3.8% |
| 40 | Fine-tuning | LLM & GenAI | 26 | 3.7% |

</details>

## Movers

Change in share of postings since 2026-12-08, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Observability | +0.64 | | Spark | -0.54 |
| MCP | +0.26 | | SQL | -0.51 |
| Fine-tuning | +0.21 | | Distributed Systems | -0.41 |
| Java | +0.15 | | Azure | -0.40 |
| RAG | +0.14 | | AWS | -0.39 |
| Embeddings | +0.13 | | MLOps | -0.37 |
| Multimodal | +0.12 | | Linux | -0.35 |
| Docker | +0.11 | | LLMs | -0.32 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,071 | 41.6% |
| other | 372 | 14.4% |
| swe | 353 | 13.7% |
| ops | 235 | 9.1% |
| product | 195 | 7.6% |
| infra | 173 | 6.7% |
| ml-ai | 87 | 3.4% |
| data | 57 | 2.2% |
| research | 32 | 1.2% |

## Disclosed pay, remote engineering roles

474 of 702 engineering postings (68%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $199,500 |
| Median | $228,950 |
| 75th | $261,000 |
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


<sub>Generated 2026-12-15T04:26:42+00:00 · 10 board(s) unreachable this run</sub>
