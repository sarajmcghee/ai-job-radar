# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-22** — tracking **2,493 open remote roles** across **86 companies** (661 of them engineering roles). 1,443 postings disclose pay. **36 appeared today.**

<sub>Remote-only: 13,930 postings were collected across all locations and 17.9% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 661 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 296 | 44.8% |
| 2 | Observability | Practices | 209 | 31.6% |
| 3 | Machine Learning | ML Fundamentals | 208 | 31.5% |
| 4 | Kubernetes | Infra & Cloud | 203 | 30.7% |
| 5 | Go | Languages | 202 | 30.6% |
| 6 | AI Agents | LLM & GenAI | 200 | 30.3% |
| 7 | LLMs | LLM & GenAI | 191 | 28.9% |
| 8 | Distributed Systems | Practices | 188 | 28.4% |
| 9 | AWS | Infra & Cloud | 165 | 25.0% |
| 10 | CI/CD | Practices | 125 | 18.9% |
| 11 | Statistics | ML Fundamentals | 122 | 18.5% |
| 12 | TypeScript | Languages | 122 | 18.5% |
| 13 | GCP | Infra & Cloud | 109 | 16.5% |
| 14 | Terraform | Infra & Cloud | 101 | 15.3% |
| 15 | SQL | Languages | 96 | 14.5% |
| 16 | Data Pipelines | Data Engineering | 90 | 13.6% |
| 17 | Java | Languages | 77 | 11.6% |
| 18 | React | Frameworks & Libraries | 75 | 11.3% |
| 19 | Airflow | Data Engineering | 61 | 9.2% |
| 20 | Rust | Languages | 61 | 9.2% |
| 21 | Evals | LLM & GenAI | 60 | 9.1% |
| 22 | Snowflake / BigQuery | Data Engineering | 58 | 8.8% |
| 23 | Security | Practices | 55 | 8.3% |
| 24 | Spark | Data Engineering | 53 | 8.0% |
| 25 | Kafka | Data Engineering | 53 | 8.0% |
| 26 | Azure | Infra & Cloud | 45 | 6.8% |
| 27 | Docker | Infra & Cloud | 45 | 6.8% |
| 28 | AI Safety | LLM & GenAI | 42 | 6.4% |
| 29 | Linux | Infra & Cloud | 41 | 6.2% |
| 30 | PyTorch | Frameworks & Libraries | 41 | 6.2% |
| 31 | MCP | LLM & GenAI | 40 | 6.1% |
| 32 | Recommender Systems | ML Fundamentals | 37 | 5.6% |
| 33 | Multimodal | LLM & GenAI | 34 | 5.1% |
| 34 | Databricks | Data Engineering | 33 | 5.0% |
| 35 | Fine-tuning | LLM & GenAI | 32 | 4.8% |
| 36 | Prompt Engineering | LLM & GenAI | 30 | 4.5% |
| 37 | MLOps | Practices | 29 | 4.4% |
| 38 | RAG | LLM & GenAI | 27 | 4.1% |
| 39 | dbt | Data Engineering | 27 | 4.1% |
| 40 | Deep Learning | ML Fundamentals | 24 | 3.6% |

</details>

## Movers

Change in share of postings since 2026-12-15, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| AI Agents | +0.61 | | Observability | -1.33 |
| Kubernetes | +0.61 | | Distributed Systems | -0.62 |
| Fine-tuning | +0.42 | | SQL | -0.55 |
| Evals | +0.41 | | Terraform | -0.47 |
| Machine Learning | +0.37 | | GCP | -0.42 |
| PyTorch | +0.26 | | Azure | -0.34 |
| CI/CD | +0.24 | | Go | -0.34 |
| Computer Vision | +0.23 | | Snowflake / BigQuery | -0.29 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,049 | 42.1% |
| other | 374 | 15.0% |
| swe | 331 | 13.3% |
| ops | 225 | 9.0% |
| product | 184 | 7.4% |
| infra | 163 | 6.5% |
| ml-ai | 86 | 3.4% |
| data | 49 | 2.0% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

439 of 661 engineering postings (66%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
| Median | $230,000 |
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


<sub>Generated 2026-12-22T15:33:38+00:00 · 10 board(s) unreachable this run</sub>
