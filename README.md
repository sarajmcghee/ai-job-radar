# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-20** — tracking **2,519 open remote roles** across **85 companies** (659 of them engineering roles). 1,468 postings disclose pay. **0 appeared today.**

<sub>Remote-only: 13,979 postings were collected across all locations and 18.0% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 659 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 294 | 44.6% |
| 2 | Machine Learning | ML Fundamentals | 210 | 31.9% |
| 3 | Observability | Practices | 210 | 31.9% |
| 4 | Kubernetes | Infra & Cloud | 200 | 30.3% |
| 5 | AI Agents | LLM & GenAI | 198 | 30.0% |
| 6 | Go | Languages | 198 | 30.0% |
| 7 | LLMs | LLM & GenAI | 193 | 29.3% |
| 8 | Distributed Systems | Practices | 188 | 28.5% |
| 9 | AWS | Infra & Cloud | 165 | 25.0% |
| 10 | TypeScript | Languages | 124 | 18.8% |
| 11 | Statistics | ML Fundamentals | 123 | 18.7% |
| 12 | CI/CD | Practices | 121 | 18.4% |
| 13 | GCP | Infra & Cloud | 108 | 16.4% |
| 14 | SQL | Languages | 98 | 14.9% |
| 15 | Terraform | Infra & Cloud | 98 | 14.9% |
| 16 | Data Pipelines | Data Engineering | 89 | 13.5% |
| 17 | Java | Languages | 77 | 11.7% |
| 18 | React | Frameworks & Libraries | 75 | 11.4% |
| 19 | Airflow | Data Engineering | 61 | 9.3% |
| 20 | Evals | LLM & GenAI | 61 | 9.3% |
| 21 | Rust | Languages | 60 | 9.1% |
| 22 | Snowflake / BigQuery | Data Engineering | 59 | 9.0% |
| 23 | Kafka | Data Engineering | 53 | 8.0% |
| 24 | Spark | Data Engineering | 52 | 7.9% |
| 25 | Security | Practices | 51 | 7.7% |
| 26 | Docker | Infra & Cloud | 46 | 7.0% |
| 27 | Azure | Infra & Cloud | 45 | 6.8% |
| 28 | AI Safety | LLM & GenAI | 41 | 6.2% |
| 29 | Linux | Infra & Cloud | 41 | 6.2% |
| 30 | PyTorch | Frameworks & Libraries | 41 | 6.2% |
| 31 | MCP | LLM & GenAI | 41 | 6.2% |
| 32 | Recommender Systems | ML Fundamentals | 37 | 5.6% |
| 33 | Multimodal | LLM & GenAI | 35 | 5.3% |
| 34 | Databricks | Data Engineering | 33 | 5.0% |
| 35 | Fine-tuning | LLM & GenAI | 32 | 4.9% |
| 36 | Prompt Engineering | LLM & GenAI | 31 | 4.7% |
| 37 | MLOps | Practices | 30 | 4.6% |
| 38 | dbt | Data Engineering | 28 | 4.2% |
| 39 | RAG | LLM & GenAI | 27 | 4.1% |
| 40 | Deep Learning | ML Fundamentals | 24 | 3.6% |

</details>

## Movers

Change in share of postings since 2026-12-13, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Fine-tuning | +0.64 | | Observability | -0.91 |
| Evals | +0.37 | | Distributed Systems | -0.77 |
| AI Agents | +0.36 | | Terraform | -0.63 |
| Computer Vision | +0.35 | | Go | -0.54 |
| Multimodal | +0.33 | | Azure | -0.46 |
| Machine Learning | +0.32 | | Databricks | -0.45 |
| PyTorch | +0.25 | | Spark | -0.42 |
| Kubernetes | +0.23 | | GCP | -0.42 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,066 | 42.3% |
| other | 374 | 14.8% |
| swe | 332 | 13.2% |
| ops | 234 | 9.3% |
| product | 186 | 7.4% |
| infra | 159 | 6.3% |
| ml-ai | 86 | 3.4% |
| data | 50 | 2.0% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

438 of 659 engineering postings (66%) publish a salary range. Figures are the midpoint of the posted band.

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


<sub>Generated 2026-12-20T14:04:53+00:00 · 10 board(s) unreachable this run</sub>
