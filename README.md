# AI Job Radar

> Daily snapshot of what AI and tech companies are hiring for in remote roles, built from public job-board APIs. Updated every morning by GitHub Actions.

**2026-12-28** — tracking **2,443 open remote roles** across **87 companies** (632 of them engineering roles). 1,431 postings disclose pay. **4 appeared today.**

<sub>Remote-only: 13,807 postings were collected across all locations and 17.7% of them were remote. Set `remote_only` to false in `config/settings.json` to track every location.</sub>

---

## Most-requested skills in remote engineering roles

Share of the 632 remote engineering postings that mention each skill.

![Top skills](docs/charts/top-skills.svg)

<details><summary>Full skill table</summary>

| # | Skill | Category | Postings | Share |
|---:|---|---|---:|---:|
| 1 | Python | Languages | 279 | 44.1% |
| 2 | Go | Languages | 199 | 31.5% |
| 3 | Observability | Practices | 198 | 31.3% |
| 4 | Machine Learning | ML Fundamentals | 197 | 31.2% |
| 5 | AI Agents | LLM & GenAI | 194 | 30.7% |
| 6 | Kubernetes | Infra & Cloud | 191 | 30.2% |
| 7 | LLMs | LLM & GenAI | 185 | 29.3% |
| 8 | Distributed Systems | Practices | 175 | 27.7% |
| 9 | AWS | Infra & Cloud | 152 | 24.1% |
| 10 | CI/CD | Practices | 117 | 18.5% |
| 11 | Statistics | ML Fundamentals | 116 | 18.4% |
| 12 | TypeScript | Languages | 114 | 18.0% |
| 13 | GCP | Infra & Cloud | 97 | 15.3% |
| 14 | Terraform | Infra & Cloud | 88 | 13.9% |
| 15 | SQL | Languages | 87 | 13.8% |
| 16 | Data Pipelines | Data Engineering | 80 | 12.7% |
| 17 | Java | Languages | 73 | 11.6% |
| 18 | React | Frameworks & Libraries | 73 | 11.6% |
| 19 | Rust | Languages | 61 | 9.7% |
| 20 | Airflow | Data Engineering | 56 | 8.9% |
| 21 | Security | Practices | 55 | 8.7% |
| 22 | Evals | LLM & GenAI | 54 | 8.5% |
| 23 | Snowflake / BigQuery | Data Engineering | 51 | 8.1% |
| 24 | Spark | Data Engineering | 48 | 7.6% |
| 25 | Kafka | Data Engineering | 48 | 7.6% |
| 26 | Docker | Infra & Cloud | 42 | 6.6% |
| 27 | AI Safety | LLM & GenAI | 41 | 6.5% |
| 28 | Azure | Infra & Cloud | 40 | 6.3% |
| 29 | MCP | LLM & GenAI | 39 | 6.2% |
| 30 | PyTorch | Frameworks & Libraries | 37 | 5.9% |
| 31 | Linux | Infra & Cloud | 36 | 5.7% |
| 32 | Recommender Systems | ML Fundamentals | 34 | 5.4% |
| 33 | Multimodal | LLM & GenAI | 32 | 5.1% |
| 34 | Fine-tuning | LLM & GenAI | 30 | 4.7% |
| 35 | Prompt Engineering | LLM & GenAI | 29 | 4.6% |
| 36 | Databricks | Data Engineering | 27 | 4.3% |
| 37 | RAG | LLM & GenAI | 26 | 4.1% |
| 38 | MLOps | Practices | 25 | 4.0% |
| 39 | Embeddings | LLM & GenAI | 24 | 3.8% |
| 40 | Deep Learning | ML Fundamentals | 23 | 3.6% |

</details>

## Movers

Change in share of postings since 2026-12-21, in percentage points.

| Rising | Δ pp | | Falling | Δ pp |
|---|---:|---|---|---:|
| AI Agents | +0.84 | | GCP | -0.40 |
| Go | +0.25 | | Terraform | -0.39 |
| LLMs | +0.21 | | Observability | -0.39 |
| Security | +0.12 | | AWS | -0.37 |
| Rust | +0.07 | | Distributed Systems | -0.36 |
| CI/CD | +0.06 | | Kubernetes | -0.33 |
| Machine Learning | +0.05 | | SQL | -0.33 |
| LangChain | +0.04 | | Docker | -0.27 |

![Skill trends](docs/charts/trends.svg)

## Where the roles are

![Role families](docs/charts/families.svg)

| Role family | Postings | Share |
|---|---:|---:|
| gtm | 1,030 | 42.2% |
| other | 372 | 15.2% |
| swe | 321 | 13.1% |
| ops | 225 | 9.2% |
| product | 184 | 7.5% |
| infra | 151 | 6.2% |
| ml-ai | 86 | 3.5% |
| data | 42 | 1.7% |
| research | 32 | 1.3% |

## Disclosed pay, remote engineering roles

420 of 632 engineering postings (66%) publish a salary range. Figures are the midpoint of the posted band.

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


<sub>Generated 2026-12-28T18:31:14+00:00 · 10 board(s) unreachable this run</sub>
