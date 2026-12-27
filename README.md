<div align="center">

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Header.svg" alt="Kushagra Bhargava - ML, MLOps, AI, RAG" width="100%"/>

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=1000&color=00C2FF&center=true&vCenter=true&width=720&lines=ML+%26+AI+Systems+Engineer+%7C+MLOps+%26+Backend+(Python%2FFastAPI);Building+Measured+RAG%2C+Semantic+Caching+%26+Drift-Gated+Pipelines;Open+Source+Contributor+%40+pgmpy+%26+skpro+%7C+2027+Batch+(8.58+CGPA)" alt="Typing SVG" />
</a>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kushagrabhargava651)
[![Email](https://img.shields.io/badge/Email-kushagrabhargava93%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kushagrabhargava93@gmail.com)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-aapnakaamkar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/aapnakaamkar)
[![Substack](https://img.shields.io/badge/Substack-Read-FF6719?style=for-the-badge&logo=substack&logoColor=white)](https://substack.com/@kushagrabhargava)
[![Phone](https://img.shields.io/badge/Call-+91_6350655535-7b2ff7?style=for-the-badge&logo=googlemessages&logoColor=white)](tel:+916350655535)

<br/>

![Location](https://img.shields.io/badge/Bengaluru,_India-05010f?style=flat-square&labelColor=302b63)
![Education](https://img.shields.io/badge/DSCE_Bengaluru_·_B.E._ISE_(2023--2027)-05010f?style=flat-square&labelColor=302b63)
![CGPA](https://img.shields.io/badge/CGPA-8.58%2F10-00c2ff?style=flat-square&labelColor=302b63)
![Status](https://img.shields.io/badge/Open_to-Internships_%26_Full--Time_(Remote_%2F_Relocation)-2ea44f?style=flat-square)

</div>

---

## About Me

> *"Measure before you claim, and report negative results as honestly as wins."*

I build end-to-end **ML, AI, and MLOps systems** with a focus on measurable engineering: leak-free evaluation, deterministic guardrails, automated retraining, and low-latency FastAPI serving.

<table>
<tr>
<td width="50%" valign="top">

**What I Build**
- **AI & LLM Systems:** Semantic caching gateways, hybrid RAG (BM25 + dense RRF), LangGraph agents with policy guardrails
- **MLOps & Serving:** FastAPI inference, Airflow DAGs, MLflow registries, Prometheus/Grafana observability, canary rollouts
- **Retrieval & Ranking:** PyTorch two-tower models, FAISS vector serving, full-catalog ranking & calibration tracking

</td>
<td width="50%" valign="top">

**Track Record**
- **ML Engineer Intern @ Fitin (Jan-Mar 2026):** Lifted churn ROC-AUC from **0.73 to 0.91** on 10,000 records; automated pipelines with Airflow, Docker Compose, and GitHub Actions
- **Open Source:** `pgmpy` ([PR #3489](https://github.com/pgmpy/pgmpy/pull/3489), 550 lines, 92% patch coverage, In Review) and `skpro` ([PR #1101](https://github.com/sktime/skpro/pull/1101), Merged)
- **Target Roles:** ML Engineer, AI Engineer, MLOps / AI Infra, Backend (Python/FastAPI)

</td>
</tr>
</table>

---

## Experience & Open Source

| Organization | Role / Contribution | Key Impact | Status |
|:--|:--|:--|:--|
| **Fitin** | ML Engineer Intern (Jan - Mar 2026) | Churn model on 10k records (**ROC-AUC 0.73 -> 0.91**) via domain features, leak-free CV, Airflow DAGs, Docker Compose, and CI/CD | Completed |
| **pgmpy** | Open Source Contributor ([PR #3489](https://github.com/pgmpy/pgmpy/pull/3489)) | Implemented `GeneralizedStructureScore` (#3391) supporting arbitrary scikit-learn regressors & SciPy noise distributions (550 lines, **92% patch coverage**) | In Review |
| **skpro** | Open Source Contributor ([PR #1101](https://github.com/sktime/skpro/pull/1101)) | Standardized `Histogram` distribution docstring to numpydoc and added runnable doctest CI example | Merged |

---

## Featured Engineering Projects

### 1. SemCache: Semantic Cache & LLM Router
`FastAPI` `ONNX` `NumPy` `SQLite WAL` `Next.js` · [Repository](https://github.com/Kushagra651/SemCache)

An OpenAI-compatible LLM gateway (`/v1/chat/completions`) with namespace-isolated semantic caching, Singleflight miss coalescing, complexity routing, and a 3-state single-probe Circuit Breaker.

<details>
<summary><b>Click to expand architecture, guardrails & measured benchmarks</b></summary>

- **Sub-0.1 ms False-Hit Guard:** Dense embeddings score near-identical queries like `Python 3.11` vs `3.12` or `with Docker` vs `without Docker` above `0.90`. SemCache runs a lexical numeric, entity, negation, and antonym guard over local ONNX (`bge-small-en-v1.5`) embeddings.
- **QQP 1,000-Pair Sweep (threshold 0.88):** Cut false-hit rate from **14.1% to 8.5%** at **56.0% recall** and **8.02 ms hit p50** (raising threshold to `0.92` drops FPR further to `4.2%`).
- **Load Test:** 200 async requests (concurrency 20) reached **68.0 req/s** with **0.00% errors** (`277.7 ms` p50), backed by 10 pytest tests and a Next.js telemetry dashboard.

</details>

---

### 2. FintelRAG: Financial Document Intelligence
`Qdrant` `BM25` `Ollama` `Groq` `DeepEval` · [Repository](https://github.com/Kushagra651/FintelRAG)

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Fintelrag.svg" alt="FintelRAG architecture" width="100%"/>

Local hybrid RAG pipeline over **7,792 section-aware, table-preserving chunks** from 6 SEC 10-K filings (Apple, Amazon, Alphabet, Microsoft, Palantir, JPMorgan), fusing 32.6K-token BM25 sparse vectors and 768-dim `nomic-embed-text` vectors in Qdrant with RRF (`k=60`).

<details>
<summary><b>Click to expand 50-QA benchmark & engineering details</b></summary>

- **Retrieval & Reranking Lift (50-QA Benchmark):** Hybrid LLM + lexical/fiscal-year reranker + post-generation citation validator raised **Term Recall@5 by +70.8%** (`0.372 -> 0.635`), **Context Precision by +65.4%** (`0.399 -> 0.660`), and achieved **97.6% citation grounding**.
- **Latency & Routing:** Pickled BM25 caching cut startup under **1s**; dynamic regex company detection bypasses LLM routing on ~70% of single-company queries. Verified with 7 offline pytest tests in GitHub Actions CI.

</details>

---

### 3. SentinelML: ML Monitoring & Auto-Retraining
`Airflow` `MLflow` `FastAPI` `PostgreSQL` `Prometheus` `Grafana` `Docker` · [Repository](https://github.com/Kushagra651/SentinelML)

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Sentinelml.svg" alt="SentinelML architecture" width="100%"/>

End-to-end production ML monitoring, delayed-label calibration tracking, shadow/canary rollout gating, and cooldown-gated retraining across 3 Airflow DAGs and Prometheus/Grafana observability.

<details>
<summary><b>Click to expand Elec2 temporal drift & canary benchmarks</b></summary>

- **Delayed-Label Concept Drift (OpenML Elec2, 15,500 streaming rows, 1,000-row label delay):** Lifted accuracy from **63.0% to 74.5%** and cut Expected Calibration Error (ECE) by **48.4%** (`0.301 -> 0.155`) across 29 retrains with **1 automated canary rollback**.
- **False-Alarm Control:** Reduced detector false alarms from **44% to 6.5%** across 14 features using Bonferroni correction and a PSI gate.
- **Serving & CI:** FastAPI serving at **~50 req/s** (`298 ms` p95); 25 pytest tests, `ruff`, `mypy`, and Docker builds green in CI.

</details>

---

### 4. QueueZero: Support Ticket Triage Agent
`LangGraph` `FastAPI` `Gemini` `Next.js` `Docker` · [Repository](https://github.com/Kushagra651/QueueZero)

4-node LangGraph pipeline (`triage -> kb_retriever -> drafter -> guardrail_router`) that classifies ticket category and priority, retrieves top-3 Help Center articles via TF-IDF, drafts `[KB-XXX]`-cited replies, and enforces deterministic escalation rules.

<details>
<summary><b>Click to expand guardrail policy & 20-ticket eval</b></summary>

- **Policy & Confidence Guardrail:** Auto-responds only when retrieval confidence is `>= 0.42`; escalates security incidents, urgent bugs, refunds over `$100`, or low-confidence tickets to a human queue.
- **20-Ticket Offline Eval (Deterministic Mode):** **100% category accuracy**, **90% routing accuracy**, **82.4% KB top-1 recall**, **100% citation validity**, and **10.3 ms median latency**, paired with a FastAPI/Next.js UI and pytest suite.

</details>

---

### 5. RecTower: Two-Tower Retrieval Recommender
`PyTorch` `FAISS` `FastAPI` `Docker` `InfoNCE`

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Rectower.svg" alt="RecTower architecture" width="100%"/>

PyTorch two-tower retriever with in-batch InfoNCE on MovieLens-1M (575K interactions, per-user leave-one-out), diagnosing popularity bias with logQ correction and serving via FAISS `IndexFlatIP` + FastAPI.

<details>
<summary><b>Click to expand ablation findings & serving latency</b></summary>

- **Full-Catalog Ranking (3,533 items):** logQ correction lifted full-catalog NDCG@10 by **2.2x** (`0.016 -> 0.0347`, 3 seeds), outperforming tuned BPR-MF (`0.0315`) and ItemKNN (`0.0308`).
- **Honest Ablation:** Matrix Factorization trained with the same InfoNCE + logQ loss scored `0.0404`, showing loss formulation mattered more than tower architecture on warm items, while two-tower enables cold-start generalization.
- **Serving:** **3.3 ms** FAISS retrieval p99 and **24.7 ms** end-to-end HTTP p99 on CPU, verified by 24 pytest tests.

</details>

---

## Tech Stack

<p align="center">
  <sub><b>LANGUAGES & CORE ML</b></sub><br/><br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/XGBoost-EA4335?style=for-the-badge" alt="XGBoost"/>
  <img src="https://img.shields.io/badge/LightGBM-02A676?style=for-the-badge" alt="LightGBM"/>
</p>

<p align="center">
  <sub><b>LLMS, AGENTS & RETRIEVAL</b></sub><br/><br/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge" alt="Qdrant"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge" alt="FAISS"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX"/>
  <img src="https://img.shields.io/badge/DeepEval-6C47FF?style=for-the-badge" alt="DeepEval"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/>
</p>

<p align="center">
  <sub><b>MLOPS, BACKEND & INFRA</b></sub><br/><br/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"/>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/>
</p>

---

## Contribution Snake & GitHub Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake-dark.svg" />
  </picture>
  <br/><br/>
  <img src="https://github-readme-stats.vercel.app/api?username=kushagra651&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&bg_color=05010f" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kushagra651&layout=compact&theme=tokyonight&hide_border=true&bg_color=05010f" height="170"/>
  <br/>
  <img src="https://streak-stats.demolab.com?user=kushagra651&theme=tokyonight&hide_border=true&background=05010f" height="160"/>
</div>

---

## Let's Connect

Actively looking for **ML Engineer, AI Engineer, MLOps / AI Infra, and Python Backend** internships or full-time roles (open to remote and relocation).

| Channel | Link |
|:--|:--|
| **Email** | [kushagrabhargava93@gmail.com](mailto:kushagrabhargava93@gmail.com) |
| **LinkedIn** | [linkedin.com/in/kushagrabhargava651](https://www.linkedin.com/in/kushagrabhargava651) |
| **GitHub** | [github.com/Kushagra651](https://github.com/Kushagra651) |
| **HuggingFace** | [huggingface.co/aapnakaamkar](https://huggingface.co/aapnakaamkar) |
| **Substack** | [substack.com/@kushagrabhargava](https://substack.com/@kushagrabhargava) |
| **Phone** | [+91 6350655535](tel:+916350655535) |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:05010f,50:302b63,100:7b2ff7&height=100&section=footer" width="100%"/>
