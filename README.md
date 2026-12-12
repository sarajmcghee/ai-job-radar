# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-12** — tracking **2,609 open remote roles** across **85 companies** (721 of them engineering roles). 1,570 postings disclose pay. **45 appeared today.**

<sub>Remote-only: 14,130 postings were collected across all locations and 18.5% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 721 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 313 | 43.4% |
| 2 | Observability | Practices | 257 | 35.6% |
| 3 | Go | Languages | 225 | 31.2% |
| 4 | Kubernetes | Infra & Cloud | 219 | 30.4% |
| 5 | Machine Learning | ML Fundamentals | 216 | 30.0% |
| 6 | Distributed Systems | Practices | 216 | 30.0% |
| 7 | AI Agents | LLM & GenAI | 213 | 29.5% |
| 8 | LLMs | LLM & GenAI | 210 | 29.1% |
| 9 | AWS | Infra & Cloud | 192 | 26.6% |
| 10 | TypeScript | Languages | 140 | 19.4% |
| 11 | CI/CD | Practices | 136 | 18.9% |
| 12 | GCP | Infra & Cloud | 128 | 17.8% |
| 13 | Statistics | ML Fundamentals | 125 | 17.3% |
| 14 | Terraform | Infra & Cloud | 121 | 16.8% |
| 15 | SQL | Languages | 118 | 16.4% |
| 16 | Data Pipelines | Data Engineering | 98 | 13.6% |
| 17 | React | Frameworks & Libraries | 86 | 11.9% |
| 18 | Java | Languages | 85 | 11.8% |
| 19 | Snowflake / BigQuery | Data Engineering | 68 | 9.4% |
| 20 | Airflow | Data Engineering | 65 | 9.0% |
| 21 | Rust | Languages | 62 | 8.6% |
| 22 | Security | Practices | 61 | 8.5% |
| 23 | Azure | Infra & Cloud | 60 | 8.3% |
| 24 | Evals | LLM & GenAI | 60 | 8.3% |
| 25 | Spark | Data Engineering | 58 | 8.0% |
| 26 | Kafka | Data Engineering | 57 | 7.9% |
| 27 | Docker | Infra & Cloud | 50 | 6.9% |
| 28 | MCP | LLM & GenAI | 49 | 6.8% |
| 29 | Linux | Infra & Cloud | 49 | 6.8% |
| 30 | AI Safety | LLM & GenAI | 43 | 6.0% |
| 31 | Databricks | Data Engineering | 36 | 5.0% |
| 32 | PyTorch | Frameworks & Libraries | 36 | 5.0% |
| 33 | Recommender Systems | ML Fundamentals | 36 | 5.0% |
| 34 | dbt | Data Engineering | 32 | 4.4% |
| 35 | Prompt Engineering | LLM & GenAI | 30 | 4.2% |
| 36 | Multimodal | LLM & GenAI | 29 | 4.0% |
| 37 | MLOps | Practices | 28 | 3.9% |
| 38 | Embeddings | LLM & GenAI | 27 | 3.7% |
| 39 | RAG | LLM & GenAI | 26 | 3.6% |
| 40 | Deep Learning | ML Fundamentals | 25 | 3.5% |

</details>

## Movers

Change in share of postings since 2026-12-05, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| Scala | +0.12 | | Observability | -1.59 |
| Docker | +0.12 | | TypeScript | -1.16 |
| Vector Databases | +0.11 | | Statistics | -1.12 |
| AI Safety | +0.09 | | AWS | -1.06 |
| LangChain | +0.09 | | Azure | -1.05 |
| Machine Learning | +0.09 | | GCP | -0.78 |
| Embeddings | +0.08 | | Distributed Systems | -0.55 |
| Go | +0.07 | | LLMs | -0.55 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,075 | 41.2% |
| other | 380 | 14.6% |
| swe | 367 | 14.1% |
| ops | 241 | 9.2% |
| product | 192 | 7.4% |
| infra | 179 | 6.9% |
| ml-ai | 84 | 3.2% |
| data | 58 | 2.2% |
| research | 33 | 1.3% |

## Disclosed pay, remote engineering roles

488 of 721 engineering postings (68%) publish a salary range. Figures are the midpoint of the posted band.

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


<sub>Generated 2026-12-12T01:08:40+00:00 · 10 board(s) unreachable this run</sub>
