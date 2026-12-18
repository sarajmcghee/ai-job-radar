# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-18** — tracking **2,554 open remote roles** across **85 companies** (677 of them engineering roles). 1,483 postings disclose pay. **45 appeared today.**

<sub>Remote-only: 13,990 postings were collected across all locations and 18.3% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 677 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 304 | 44.9% |
| 2 | Observability | Practices | 228 | 33.7% |
| 3 | Machine Learning | ML Fundamentals | 213 | 31.5% |
| 4 | AI Agents | LLM & GenAI | 205 | 30.3% |
| 5 | Kubernetes | Infra & Cloud | 204 | 30.1% |
| 6 | Go | Languages | 204 | 30.1% |
| 7 | LLMs | LLM & GenAI | 201 | 29.7% |
| 8 | Distributed Systems | Practices | 195 | 28.8% |
| 9 | AWS | Infra & Cloud | 167 | 24.7% |
| 10 | CI/CD | Practices | 129 | 19.1% |
| 11 | Statistics | ML Fundamentals | 127 | 18.8% |
| 12 | TypeScript | Languages | 126 | 18.6% |
| 13 | GCP | Infra & Cloud | 110 | 16.2% |
| 14 | Terraform | Infra & Cloud | 100 | 14.8% |
| 15 | SQL | Languages | 98 | 14.5% |
| 16 | Data Pipelines | Data Engineering | 89 | 13.1% |
| 17 | Java | Languages | 78 | 11.5% |
| 18 | React | Frameworks & Libraries | 77 | 11.4% |
| 19 | Airflow | Data Engineering | 62 | 9.2% |
| 20 | Evals | LLM & GenAI | 61 | 9.0% |
| 21 | Rust | Languages | 60 | 8.9% |
| 22 | Snowflake / BigQuery | Data Engineering | 60 | 8.9% |
| 23 | Kafka | Data Engineering | 53 | 7.8% |
| 24 | Security | Practices | 53 | 7.8% |
| 25 | Spark | Data Engineering | 52 | 7.7% |
| 26 | PyTorch | Frameworks & Libraries | 48 | 7.1% |
| 27 | MCP | LLM & GenAI | 43 | 6.4% |
| 28 | Linux | Infra & Cloud | 42 | 6.2% |
| 29 | Azure | Infra & Cloud | 42 | 6.2% |
| 30 | AI Safety | LLM & GenAI | 41 | 6.1% |
| 31 | Docker | Infra & Cloud | 41 | 6.1% |
| 32 | Fine-tuning | LLM & GenAI | 39 | 5.8% |
| 33 | Recommender Systems | ML Fundamentals | 37 | 5.5% |
| 34 | Multimodal | LLM & GenAI | 35 | 5.2% |
| 35 | Databricks | Data Engineering | 33 | 4.9% |
| 36 | MLOps | Practices | 30 | 4.4% |
| 37 | GPU Clusters | Infra & Cloud | 30 | 4.4% |
| 38 | dbt | Data Engineering | 28 | 4.1% |
| 39 | RAG | LLM & GenAI | 27 | 4.0% |
| 40 | Embeddings | LLM & GenAI | 27 | 4.0% |

</details>

## Movers

Change in share of postings since 2026-12-11, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Fine-tuning | +0.97 | | Distributed Systems | -0.71 |
| AI Agents | +0.83 | | Go | -0.63 |
| PyTorch | +0.58 | | Terraform | -0.60 |
| Machine Learning | +0.51 | | AWS | -0.54 |
| Evals | +0.37 | | Spark | -0.52 |
| Multimodal | +0.30 | | Azure | -0.52 |
| Reinforcement Learning | +0.29 | | GCP | -0.48 |
| Computer Vision | +0.22 | | Linux | -0.42 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,078 | 42.2% |
| other | 372 | 14.6% |
| swe | 342 | 13.4% |
| ops | 232 | 9.1% |
| product | 195 | 7.6% |
| infra | 165 | 6.5% |
| ml-ai | 88 | 3.4% |
| data | 50 | 2.0% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

447 of 677 engineering postings (66%) publish a salary range. Figures are the midpoint of the posted band.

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


<sub>Generated 2026-12-18T14:40:20+00:00 · 10 board(s) unreachable this run</sub>
