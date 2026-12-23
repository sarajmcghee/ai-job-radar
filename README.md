# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-23** — tracking **2,441 open remote roles** across **86 companies** (638 of them engineering roles). 1,424 postings disclose pay. **29 appeared today.**

<sub>Remote-only: 13,884 postings were collected across all locations and 17.6% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 638 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 285 | 44.7% |
| 2 | Machine Learning | ML Fundamentals | 202 | 31.7% |
| 3 | Go | Languages | 198 | 31.0% |
| 4 | Observability | Practices | 197 | 30.9% |
| 5 | AI Agents | LLM & GenAI | 194 | 30.4% |
| 6 | Kubernetes | Infra & Cloud | 190 | 29.8% |
| 7 | LLMs | LLM & GenAI | 185 | 29.0% |
| 8 | Distributed Systems | Practices | 173 | 27.1% |
| 9 | AWS | Infra & Cloud | 151 | 23.7% |
| 10 | Statistics | ML Fundamentals | 121 | 19.0% |
| 11 | CI/CD | Practices | 118 | 18.5% |
| 12 | TypeScript | Languages | 115 | 18.0% |
| 13 | GCP | Infra & Cloud | 98 | 15.4% |
| 14 | SQL | Languages | 93 | 14.6% |
| 15 | Terraform | Infra & Cloud | 90 | 14.1% |
| 16 | Data Pipelines | Data Engineering | 84 | 13.2% |
| 17 | Java | Languages | 74 | 11.6% |
| 18 | React | Frameworks & Libraries | 74 | 11.6% |
| 19 | Rust | Languages | 60 | 9.4% |
| 20 | Airflow | Data Engineering | 57 | 8.9% |
| 21 | Evals | LLM & GenAI | 56 | 8.8% |
| 22 | Security | Practices | 55 | 8.6% |
| 23 | Snowflake / BigQuery | Data Engineering | 54 | 8.5% |
| 24 | Spark | Data Engineering | 50 | 7.8% |
| 25 | Kafka | Data Engineering | 48 | 7.5% |
| 26 | Docker | Infra & Cloud | 42 | 6.6% |
| 27 | AI Safety | LLM & GenAI | 41 | 6.4% |
| 28 | Azure | Infra & Cloud | 39 | 6.1% |
| 29 | PyTorch | Frameworks & Libraries | 38 | 6.0% |
| 30 | MCP | LLM & GenAI | 38 | 6.0% |
| 31 | Linux | Infra & Cloud | 36 | 5.6% |
| 32 | Recommender Systems | ML Fundamentals | 35 | 5.5% |
| 33 | Multimodal | LLM & GenAI | 33 | 5.2% |
| 34 | Fine-tuning | LLM & GenAI | 30 | 4.7% |
| 35 | Prompt Engineering | LLM & GenAI | 29 | 4.5% |
| 36 | Databricks | Data Engineering | 28 | 4.4% |
| 37 | MLOps | Practices | 26 | 4.1% |
| 38 | RAG | LLM & GenAI | 26 | 4.1% |
| 39 | TensorFlow | Frameworks & Libraries | 24 | 3.8% |
| 40 | dbt | Data Engineering | 24 | 3.8% |

</details>

## Movers

Change in share of postings since 2026-12-16, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Machine Learning | +0.33 | | Observability | -1.64 |
| Computer Vision | +0.31 | | Distributed Systems | -0.94 |
| Rust | +0.16 | | Terraform | -0.87 |
| Prompt Engineering | +0.14 | | GCP | -0.81 |
| React | +0.12 | | AWS | -0.59 |
| Security | +0.12 | | Azure | -0.44 |
| Fine-tuning | +0.12 | | SQL | -0.43 |
| Vector Databases | +0.12 | | Linux | -0.38 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,027 | 42.1% |
| other | 371 | 15.2% |
| swe | 322 | 13.2% |
| ops | 222 | 9.1% |
| product | 183 | 7.5% |
| infra | 150 | 6.1% |
| ml-ai | 87 | 3.6% |
| data | 47 | 1.9% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

424 of 638 engineering postings (66%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
| Median | $230,100 |
| 75th | $268,900 |
| 90th | $319,200 |

<details><summary>Highest disclosed engineering bands by company</summary>

| Company | Top posted midpoint |
|---|---:|
| Anthropic | $675,000 |
| OpenAI | $455,500 |
| Cohere | $377,500 |
| Pinterest | $371,087 |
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


<sub>Generated 2026-12-23T15:29:25+00:00 · 10 board(s) unreachable this run</sub>
