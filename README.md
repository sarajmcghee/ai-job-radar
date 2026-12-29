# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-29** — tracking **2,440 open remote roles** across **87 companies** (626 of them engineering roles). 1,429 postings disclose pay. **6 appeared today.**

<sub>Remote-only: 13,759 postings were collected across all locations and 17.7% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 626 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 278 | 44.4% |
| 2 | Go | Languages | 198 | 31.6% |
| 3 | Observability | Practices | 194 | 31.0% |
| 4 | Machine Learning | ML Fundamentals | 190 | 30.4% |
| 5 | Kubernetes | Infra & Cloud | 188 | 30.0% |
| 6 | AI Agents | LLM & GenAI | 187 | 29.9% |
| 7 | LLMs | LLM & GenAI | 179 | 28.6% |
| 8 | Distributed Systems | Practices | 176 | 28.1% |
| 9 | AWS | Infra & Cloud | 145 | 23.2% |
| 10 | CI/CD | Practices | 116 | 18.5% |
| 11 | TypeScript | Languages | 116 | 18.5% |
| 12 | Statistics | ML Fundamentals | 111 | 17.7% |
| 13 | GCP | Infra & Cloud | 90 | 14.4% |
| 14 | SQL | Languages | 86 | 13.7% |
| 15 | Terraform | Infra & Cloud | 83 | 13.3% |
| 16 | Data Pipelines | Data Engineering | 79 | 12.6% |
| 17 | React | Frameworks & Libraries | 74 | 11.8% |
| 18 | Java | Languages | 73 | 11.7% |
| 19 | Rust | Languages | 62 | 9.9% |
| 20 | Airflow | Data Engineering | 55 | 8.8% |
| 21 | Evals | LLM & GenAI | 55 | 8.8% |
| 22 | Security | Practices | 53 | 8.5% |
| 23 | Snowflake / BigQuery | Data Engineering | 51 | 8.1% |
| 24 | Kafka | Data Engineering | 49 | 7.8% |
| 25 | Spark | Data Engineering | 45 | 7.2% |
| 26 | AI Safety | LLM & GenAI | 39 | 6.2% |
| 27 | MCP | LLM & GenAI | 39 | 6.2% |
| 28 | PyTorch | Frameworks & Libraries | 37 | 5.9% |
| 29 | Docker | Infra & Cloud | 37 | 5.9% |
| 30 | Linux | Infra & Cloud | 36 | 5.8% |
| 31 | Recommender Systems | ML Fundamentals | 34 | 5.4% |
| 32 | Azure | Infra & Cloud | 33 | 5.3% |
| 33 | Multimodal | LLM & GenAI | 32 | 5.1% |
| 34 | Fine-tuning | LLM & GenAI | 30 | 4.8% |
| 35 | RAG | LLM & GenAI | 27 | 4.3% |
| 36 | Databricks | Data Engineering | 25 | 4.0% |
| 37 | MLOps | Practices | 25 | 4.0% |
| 38 | Prompt Engineering | LLM & GenAI | 24 | 3.8% |
| 39 | Embeddings | LLM & GenAI | 24 | 3.8% |
| 40 | Deep Learning | ML Fundamentals | 23 | 3.7% |

</details>

## Movers

Change in share of postings since 2026-12-22, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| AI Agents | +0.36 | | AWS | -0.71 |
| Go | +0.25 | | Terraform | -0.66 |
| Rust | +0.10 | | GCP | -0.64 |
| LangChain | +0.08 | | Kubernetes | -0.54 |
| MCP | +0.06 | | Azure | -0.49 |
| React | +0.06 | | Docker | -0.45 |
| Snowflake / BigQuery | +0.06 | | Observability | -0.42 |
| RAG | +0.05 | | Python | -0.40 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,039 | 42.6% |
| other | 369 | 15.1% |
| swe | 323 | 13.2% |
| ops | 223 | 9.1% |
| product | 183 | 7.5% |
| infra | 149 | 6.1% |
| ml-ai | 81 | 3.3% |
| data | 41 | 1.7% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

418 of 626 engineering postings (67%) publish a salary range. Figures are the midpoint of the posted band.

| Percentile | Midpoint |
|---|---:|
| 25th | $202,482 |
| Median | $230,100 |
| 75th | $268,900 |
| 90th | $320,142 |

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


<sub>Generated 2026-12-29T16:13:12+00:00 · 10 board(s) unreachable this run</sub>
