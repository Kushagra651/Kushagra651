<div align="center">

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Header.svg" alt="Kushagra Bhargava · ML · MLOps · AI · RAG" width="100%"/>

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&duration=2800&pause=900&color=0284C7&center=true&vCenter=true&width=760&lines=ML+%26+AI+Systems+Engineer+%7C+Python+%2B+FastAPI+%2B+PyTorch;Retrieval%2C+Semantic+Caching+%26+Drift-Gated+ML+Pipelines;Open+Source+%40+pgmpy+%26+skpro+%7C+2027+Batch+(8.58+CGPA)" alt="Typing SVG" />
</a>

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-kushagrabhargava.vercel.app-F59E0B?style=for-the-badge&logo=vercel&logoColor=black)](https://kushagrabhargava.vercel.app)
[![LinkedIn](https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/badge-linkedin.svg)](https://www.linkedin.com/in/kushagrabhargava651)
[![Email](https://img.shields.io/badge/Email-kushagrabhargava93%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:kushagrabhargava93@gmail.com)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-aapnakaamkar-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/aapnakaamkar)
[![Substack](https://img.shields.io/badge/Substack-Writing-FF6719?style=for-the-badge&logo=substack&logoColor=white)](https://substack.com/@kushagrabhargava)

<br/>

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/status-bar.svg" alt="Bengaluru, India · DSCE B.E. ISE 2027 (8.58 CGPA) · Open to Internships and Full-Time" width="760"/>

</div>

---

> *"Throughout heaven and earth, I alone measure before I claim."*

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Impact.svg" alt="Domain Metrics" width="100%"/>

---

## ✦ EXPERIENCE & OPEN SOURCE

<table>
<tr>
<td width="50%" valign="top">

**💼 Fitin — ML Engineer Intern** *(Jan – Mar 2026)*
- Churn-prediction pipeline on **10,000 records**: lifted **ROC-AUC 0.73 → 0.91** via domain features & leak-free 5-fold CV
- Automated batch scoring with **Apache Airflow**, **Docker Compose**, and **GitHub Actions CI/CD**

</td>
<td width="50%" valign="top">

**🌐 Open Source Contributions**
- **pgmpy** ([PR #3489](https://github.com/pgmpy/pgmpy/pull/3489), *In Review*): `GeneralizedStructureScore` supporting arbitrary `scikit-learn` regressors & `SciPy` noise (550 lines, **92% coverage**)
- **skpro** ([PR #1101](https://github.com/sktime/skpro/pull/1101), *Merged*): `Histogram` distribution numpydoc & doctest CI example

</td>
</tr>
</table>

---

## ✦ FEATURED SYSTEMS

### ⚡ SemCache — Semantic Cache & LLM Router
`FastAPI` `ONNX` `NumPy` `SQLite WAL` `Next.js` · [Repository](https://github.com/Kushagra651/SemCache)

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Semcache.svg" alt="SemCache architecture" width="100%"/>

<details>
<summary><b>Click for guardrails &amp; load-test benchmarks</b></summary>

- **Why:** Dense embeddings assign `>0.90` cosine similarity to `Python 3.11` vs `3.12` or `with Docker` vs `without Docker`. A `<0.1 ms` lexical guard catches numeric, entity, negation, and antonym flips.
- **Measured:** QQP 1,000-pair FPR cut **14.1% → 8.5%** (`0.88` threshold, `8.02 ms` hit p50); **68.0 req/s** @ concurrency 20 (**200/200 HTTP 200** in local cache/simulation mode, `10` pytest tests).

</details>

---

### 🔍 FintelRAG — Financial Document Intelligence
`Qdrant` `BM25` `Ollama` `Groq` `DeepEval` · [Repository](https://github.com/Kushagra651/FintelRAG)

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Fintelrag.svg" alt="FintelRAG architecture" width="100%"/>

<details>
<summary><b>Click for 50-QA benchmark &amp; honest trade-offs</b></summary>

- **Measured (7,792 chunks across 6 SEC 10-Ks):** Term Recall@5 **+70.8%** (`0.372 → 0.635`), Context Precision **+65.4%** (`0.399 → 0.660`), **97.6%** verified citation grounding (`7` offline pytest tests).
- **Honest Trade-off:** Baseline faithfulness (`0.914`) appeared higher only because it abstained on `26/50` queries; the full pipeline retrieved the tables and answered `+70%` more exact figures.

</details>

---

### 🛡️ SentinelML — Monitoring & Auto-Retraining
`Airflow` `MLflow` `FastAPI` `Prometheus` `Grafana` `Docker` · [Repository](https://github.com/Kushagra651/SentinelML)

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Sentinelml.svg" alt="SentinelML architecture" width="100%"/>

<details>
<summary><b>Click for Elec2 temporal drift &amp; canary results</b></summary>

- **Delayed-Label Stream (OpenML Elec2, 15.5k rows, 1,000-row delay):** Accuracy **63.0% → 74.5%**, ECE **-48.4%** (`0.301 → 0.155`), `29` retrains with `1` automated SLO canary rollback.
- **False-Alarm Control:** Bonferroni + PSI gate cut false alarms **44% → 6.5%** across 14 features; `~50 req/s` (`298 ms` p95), `25` pytest tests.

</details>

---

### 🎫 QueueZero — Support Ticket Triage Agent
`LangGraph` `FastAPI` `Gemini` `Next.js` `Docker` · [Repository](https://github.com/Kushagra651/QueueZero)

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Queuezero.svg" alt="QueueZero architecture" width="100%"/>

<details>
<summary><b>Click for guardrail policy &amp; 20-ticket eval</b></summary>

- **Policy Guardrail:** Auto-responds only at confidence `>= 0.42`; escalates security incidents, urgent bugs, `$100+` refunds, or low-confidence tickets.
- **20-Ticket Eval (Deterministic Mode):** **100%** category accuracy, **90%** routing accuracy, **82.4%** KB top-1 recall, **100%** citation validity, **10.3 ms** median latency.

</details>

---

### 🎯 RecTower — Two-Tower Retrieval Recommender
`PyTorch` `FAISS` `FastAPI` `Docker` `InfoNCE`

<img src="https://raw.githubusercontent.com/Kushagra651/Kushagra651/main/assets/Rectower.svg" alt="RecTower architecture" width="100%"/>

<details>
<summary><b>Click for ablation findings &amp; FAISS serving latency</b></summary>

- **Full-Catalog Ranking (MovieLens-1M, 3,533 items):** logQ correction lifted NDCG@10 **2.2x** (`0.016 → 0.0347`, 3 seeds) over tuned BPR-MF (`0.0315`) and ItemKNN (`0.0308`).
- **Honest Ablation:** MF with the same InfoNCE + logQ loss scored `0.0404` on warm items, while two-tower enables cold-start generalization. FAISS serving: **3.3 ms** retrieval p99 (`24.7 ms` HTTP p99, `24` pytest tests).

</details>

---

## ✦ TECH STACK

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge" alt="Qdrant"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge" alt="FAISS"/>
  <img src="https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX"/>
  <img src="https://img.shields.io/badge/Airflow-017CEE?style=for-the-badge&logo=apacheairflow&logoColor=white" alt="Airflow"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" alt="MLflow"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus"/>
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
</p>

---

## ✦ CONTRIBUTION SNAKE

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/kushagra651/kushagra651/output/github-snake-dark.svg" />
  </picture>
</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:05010f,50:302b63,100:7b2ff7&height=100&section=footer" width="100%"/>
