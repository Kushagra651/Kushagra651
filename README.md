<div align="center">

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Header.svg" alt="Kushagra Bhargava" width="100%"/>

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=00C2FF&center=true&vCenter=true&width=760&lines=ML+%26+AI+Systems+Engineer+%7C+Python+%2B+FastAPI+%2B+PyTorch;I+build+retrieval%2C+caching%2C+and+drift-gated+ML+pipelines.;Every+claim+is+benchmarked%2C+and+every+failure+mode+is+documented." alt="Typing SVG" />
</a>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kushagrabhargava651-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kushagrabhargava651)
[![Email](https://img.shields.io/badge/Email-kushagrabhargava93%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kushagrabhargava93@gmail.com)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-aapnakaamkar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/aapnakaamkar)
[![Substack](https://img.shields.io/badge/Substack-Writing-FF6719?style=for-the-badge&logo=substack&logoColor=white)](https://substack.com/@kushagrabhargava)

<br/>

![Bengaluru](https://img.shields.io/badge/Bengaluru,_India-0D1117?style=flat-square&logo=googlemaps&logoColor=00C2FF)
![Education](https://img.shields.io/badge/DSCE_·_B.E._ISE_(2023--2027)_·_8.58_CGPA-0D1117?style=flat-square)
![Roles](https://img.shields.io/badge/Open_to-ML_%7C_AI_%7C_MLOps_%7C_Python_Backend-2EA44F?style=flat-square)

</div>

---

### Snapshot: What I Bring to an Engineering Team

<table>
<tr>
<td align="center" width="25%">
  <h3>0.73 &rarr; 0.91</h3>
  <sub><b>Churn ROC-AUC</b><br/>Fitin ML Intern (10k records, leak-free 5-fold CV + Airflow)</sub>
</td>
<td align="center" width="25%">
  <h3>-48.4% ECE</h3>
  <sub><b>Delayed-Label Calibration</b><br/>SentinelML on Elec2 (15.5k rows, canary rollback gate)</sub>
</td>
<td align="center" width="25%">
  <h3>+70.8% R@5</h3>
  <sub><b>Hybrid SEC 10-K RAG</b><br/>FintelRAG (7,792 chunks, 97.6% citation grounding)</sub>
</td>
<td align="center" width="25%">
  <h3>68.0 req/s</h3>
  <sub><b>Semantic LLM Gateway</b><br/>SemCache (8.02 ms hit p50, 0.00% errors @ 20 conc.)</sub>
</td>
</tr>
</table>

---

### Hard Engineering Problems I've Solved

Most student portfolios only show the happy path. I design around the failure modes that break ML systems in production:

| Failure Mode | Why Naive Systems Break | How I Solved It | Measured Outcome |
|:--|:--|:--|:--|
| **Semantic Cache False Hits** | `Python 3.11` vs `3.12` or `with` vs `without Docker` score `>0.90` cosine similarity | `<0.1 ms` lexical guard (numeric, entity, negation, antonym) over ONNX embeddings | QQP FPR cut **14.1% &rarr; 8.5%** (`0.88` thresh) |
| **Drift Alarm Fatigue** | Testing 14 features independently at `p<0.05` fires false alarms on 44-62% of clean windows | Bonferroni correction + PSI magnitude gate + 12h retrain cooldown | False-alarm rate cut **44% &rarr; 6.5%** |
| **Inflated Recommender Evals** | Sampled `1+99` ranking and leaky cold-start splits hide popularity bias | Full-catalog ranking (3,533 items) + logQ correction + 3-seed ablations | NDCG@10 lifted **2.2x** (`0.016 &rarr; 0.0347`) |
| **10-K Table Slicing & Phantom Citations** | Fixed chunking splits financial tables; LLMs invent `[chunk_N]` tags | Section-aware table-preserving chunker + post-generation citation validator | **97.6%** verified inline citation grounding |

---

### Experience & Open Source

<table>
<tr>
<td width="50%" valign="top">

#### Experience
**Fitin** · *ML Engineer Intern* (`Jan 2026 - Mar 2026`)
- Built a customer churn-prediction pipeline on **10,000 records**, lifting **ROC-AUC from 0.73 to 0.91** via domain interaction features and leak-free 5-fold stratified CV.
- Automated preprocessing and batch scoring with **Apache Airflow DAGs**, **Docker Compose**, and **GitHub Actions CI/CD** with pytest validation.

</td>
<td width="50%" valign="top">

#### Open Source
- **pgmpy** · [`PR #3489`](https://github.com/pgmpy/pgmpy/pull/3489) *(In Review)* — Implemented `GeneralizedStructureScore` (#3391) supporting arbitrary `scikit-learn` regressors and `SciPy` noise distributions with AIC/BIC/custom penalties (**550 lines, 92% patch coverage**).
- **skpro** · [`PR #1101`](https://github.com/sktime/skpro/pull/1101) *(Merged)* — Standardized `Histogram` distribution numpydoc and integrated a runnable doctest CI example.

</td>
</tr>
</table>

---

### Systems & Projects

<table>
<tr>
<td width="50%" valign="top">

#### 1. SemCache — Semantic Cache & LLM Router
`FastAPI` `ONNX` `NumPy` `SQLite WAL` `Next.js`

OpenAI-compatible gateway (`/v1/chat/completions`) that cuts LLM latency and cost without cross-tenant bleed or stampedes.

- **Key Metrics:** `8.02 ms` hit p50 · `68.0 req/s` @ 20 conc. · `14.1% -> 8.5%` QQP FPR · `10` pytest tests
- **Repo:** [Kushagra651/SemCache](https://github.com/Kushagra651/SemCache)

<details>
<summary><b>Architecture & Benchmarks</b></summary>

```mermaid
flowchart LR
  P[Prompt + Tenant] --> E[ONNX bge-small]
  E --> C{Namespace Cache<br/>+ 0.1ms Guard}
  C -->|Hit| R[8ms Response]
  C -->|Miss| SF[Singleflight<br/>Coalescer]
  SF --> RT[Complexity Router]
  RT --> CB[3-State Circuit Breaker<br/>Groq / Gemini]
```

- Partitioned by `SHA-256(tenant_id || system_prompt)[:16]`.
- Excludes degraded fallback responses from poisoning the cache.
- Load-tested at 200 async requests (concurrency 20): `0.00%` errors, `277.7 ms` p50.

</details>

</td>
<td width="50%" valign="top">

#### 2. FintelRAG — Financial Document Intelligence
`Qdrant` `BM25` `Ollama` `Groq` `DeepEval`

Privacy-first hybrid RAG over **7,792 chunks** from 6 SEC 10-K filings (AAPL, AMZN, GOOGL, MSFT, PLTR, JPM).

- **Key Metrics:** `+70.8%` Term Recall@5 · `+65.4%` Context Precision · `97.6%` Citation Grounding · `7` pytest tests
- **Repo:** [Kushagra651/FintelRAG](https://github.com/Kushagra651/FintelRAG)

<details>
<summary><b>Architecture & Benchmarks</b></summary>

```mermaid
flowchart LR
  Q[Query] --> R{Regex Company<br/>Pre-Route ~0ms}
  R -->|70% single-co| H[Qdrant Dense +<br/>32.6K BM25 RRF]
  R -->|Comparative| L[LLM Decomposer] --> H
  H --> RR[Hybrid LLM +<br/>Fiscal-Year Reranker]
  RR --> G[Gen + Citation<br/>Validator]
```

- Pickled `BM25Okapi` index cuts cold startup under `1s`.
- Honest trade-off: faithfulness shifted `0.914 -> 0.811` because the dense baseline abstained on 26/50 queries while the full pipeline answered `+70%` more exact figures.

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 3. SentinelML — Monitoring & Auto-Retraining
`Airflow` `MLflow` `FastAPI` `Prometheus` `Grafana` `Docker`

Production ML observability, delayed-label calibration tracking, and SLO-gated canary rollouts.

- **Key Metrics:** `63.0% -> 74.5%` Elec2 Acc · `-48.4%` ECE · `44% -> 6.5%` False Alarms · `25` pytest tests
- **Repo:** [Kushagra651/SentinelML](https://github.com/Kushagra651/SentinelML)

<details>
<summary><b>Architecture & Benchmarks</b></summary>

```mermaid
flowchart LR
  API[FastAPI ~50 req/s] --> PG[(Postgres Logs)]
  API --> PM[Prometheus / Grafana]
  PG --> D1[Airflow: Drift +<br/>Bonferroni/PSI]
  D1 --> D2[Cooldown Gate] --> D3[Retrain +<br/>Canary SLO Gate]
```

- Evaluated on **OpenML Elec2** (`15,500` streaming rows, `1,000`-row label delay): `29` retrains with `1` automated canary rollback.
- CI runs `ruff`, `mypy`, `pytest`, and multi-stage Docker builds.

</details>

</td>
<td width="50%" valign="top">

#### 4. QueueZero & RecTower
`LangGraph` `PyTorch` `FAISS` `FastAPI` `Docker`

- **QueueZero ([Repo](https://github.com/Kushagra651/QueueZero)):** 4-node LangGraph support triage agent (`triage -> kb_retriever -> drafter -> guardrail_router`). Enforces confidence (`>=0.42`) and policy escalations (security, urgent bugs, `$100+` refunds). **90% routing accuracy**, **82.4% KB top-1 recall**, **100% citation validity** on 20-ticket eval (`10.3 ms` deterministic median).
- **RecTower:** PyTorch two-tower retriever on MovieLens-1M (`575K` interactions) with logQ popularity correction. **2.2x full-catalog NDCG@10 lift** (`0.016 -> 0.0347`), served via FAISS `IndexFlatIP` + FastAPI at **3.3 ms retrieval p99** (`24.7 ms` HTTP p99, `24` pytest tests). Honest ablation: MF with same loss scored `0.0404`, showing loss mattered more than architecture on warm items.

</td>
</tr>
</table>

---

### Core Stack

| Area | Tools |
|:--|:--|
| **Languages** | `Python` `SQL` `TypeScript` `C++` `Bash` |
| **ML & Retrieval** | `PyTorch` `scikit-learn` `XGBoost` `LightGBM` `FAISS` `Qdrant` `ONNX` `BM25` |
| **LLMs & Evals** | `LangGraph` `MCP` `DeepEval` `Ollama` `Groq` `Gemini` |
| **MLOps & Backend** | `FastAPI` `Pydantic` `Apache Airflow` `MLflow` `Docker` `Prometheus` `Grafana` `GitHub Actions` `pytest` |
| **Data & Web** | `PostgreSQL` `SQLite` `AWS (EC2, S3)` `Next.js` |

---

### Activity & Stats

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake-dark.svg" />
  </picture>
  <br/><br/>
  <img src="https://github-readme-stats.vercel.app/api?username=kushagra651&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&bg_color=05010f" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kushagra651&layout=compact&theme=tokyonight&hide_border=true&bg_color=05010f" height="165"/>
  <br/>
  <img src="https://streak-stats.demolab.com?user=kushagra651&theme=tokyonight&hide_border=true&background=05010f" height="155"/>
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:05010f,50:302b63,100:7b2ff7&height=90&section=footer" width="100%"/>
