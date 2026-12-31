# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-31** — tracking **2,373 open remote roles** across **88 companies** (623 of them engineering roles). 1,370 postings disclose pay. **9 appeared today.**

<sub>Remote-only: 13,671 postings were collected across all locations and 17.4% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 623 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 277 | 44.5% |
| 2 | Go | Languages | 196 | 31.5% |
| 3 | Observability | Practices | 192 | 30.8% |
| 4 | Machine Learning | ML Fundamentals | 188 | 30.2% |
| 5 | Kubernetes | Infra & Cloud | 186 | 29.9% |
| 6 | AI Agents | LLM & GenAI | 185 | 29.7% |
| 7 | LLMs | LLM & GenAI | 176 | 28.3% |
| 8 | Distributed Systems | Practices | 176 | 28.3% |
| 9 | AWS | Infra & Cloud | 145 | 23.3% |
| 10 | CI/CD | Practices | 116 | 18.6% |
| 11 | TypeScript | Languages | 115 | 18.5% |
| 12 | Statistics | ML Fundamentals | 109 | 17.5% |
| 13 | GCP | Infra & Cloud | 91 | 14.6% |
| 14 | SQL | Languages | 85 | 13.6% |
| 15 | Terraform | Infra & Cloud | 84 | 13.5% |
| 16 | Data Pipelines | Data Engineering | 79 | 12.7% |
| 17 | Java | Languages | 73 | 11.7% |
| 18 | React | Frameworks & Libraries | 73 | 11.7% |
| 19 | Rust | Languages | 62 | 10.0% |
| 20 | Airflow | Data Engineering | 56 | 9.0% |
| 21 | Evals | LLM & GenAI | 54 | 8.7% |
| 22 | Security | Practices | 53 | 8.5% |
| 23 | Snowflake / BigQuery | Data Engineering | 50 | 8.0% |
| 24 | Kafka | Data Engineering | 49 | 7.9% |
| 25 | Spark | Data Engineering | 44 | 7.1% |
| 26 | AI Safety | LLM & GenAI | 38 | 6.1% |
| 27 | MCP | LLM & GenAI | 38 | 6.1% |
| 28 | Linux | Infra & Cloud | 37 | 5.9% |
| 29 | PyTorch | Frameworks & Libraries | 37 | 5.9% |
| 30 | Docker | Infra & Cloud | 37 | 5.9% |
| 31 | Recommender Systems | ML Fundamentals | 34 | 5.5% |
| 32 | Multimodal | LLM & GenAI | 32 | 5.1% |
| 33 | Azure | Infra & Cloud | 32 | 5.1% |
| 34 | Fine-tuning | LLM & GenAI | 29 | 4.7% |
| 35 | RAG | LLM & GenAI | 25 | 4.0% |
| 36 | Databricks | Data Engineering | 24 | 3.9% |
| 37 | Embeddings | LLM & GenAI | 24 | 3.9% |
| 38 | TensorFlow | Frameworks & Libraries | 23 | 3.7% |
| 39 | MLOps | Practices | 23 | 3.7% |
| 40 | Prompt Engineering | LLM & GenAI | 23 | 3.7% |

</details>

## Movers

Change in share of postings since 2026-12-24, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| CI/CD | +0.43 | | Databricks | -0.41 |
| Distributed Systems | +0.41 | | Spark | -0.32 |
| TypeScript | +0.35 | | Statistics | -0.31 |
| Observability | +0.31 | | AI Safety | -0.23 |
| Python | +0.29 | | Machine Learning | -0.23 |
| AI Agents | +0.26 | | Prompt Engineering | -0.19 |
| Kubernetes | +0.22 | | Snowflake / BigQuery | -0.14 |
| Go | +0.18 | | Azure | -0.12 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 997 | 42.0% |
| other | 371 | 15.6% |
| swe | 320 | 13.5% |
| ops | 201 | 8.5% |
| product | 181 | 7.6% |
| infra | 151 | 6.4% |
| ml-ai | 80 | 3.4% |
| data | 40 | 1.7% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

414 of 623 engineering postings (66%) publish a salary range. Figures are the midpoint of the posted band.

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
| Coinbase | $320,142 |
| Instacart | $312,500 |
| Discord | $310,000 |
| Agility Robotics | $305,000 |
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


<sub>Generated 2026-12-31T15:58:48+00:00 · 11 board(s) unreachable this run</sub>
