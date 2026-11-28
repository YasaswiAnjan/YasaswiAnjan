<div align="center">

# Chittajallu Sree Yasaswi Anjan

**ML & NLP student · Researcher · Builder**

*I turn research ideas into working systems — adaptive-depth transformers, temporal knowledge graphs, and production RAG services. The work below is the proof.*

[![GitHub followers](https://img.shields.io/github/followers/YasaswiAnjan?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YasaswiAnjan)

</div>

---

## The numbers — real, from GitHub, 28 Nov 2026

| | |
| :--- | :--- |
| **Public repos** | 5 |
| **Public commits** | 20 — mostly single-commit uploads of finished work, not daily drips |
| **Followers** | 1 |
| **Stars / forks** | 0 / 0 |
| **On GitHub since** | 24 Oct 2023 |
| **Most recent push** | 27 Nov 2026 — `Temporal-graph` |
| **Main languages** | Python · Jupyter Notebook · HTML · CSS · Shell |

No inflated stats here. The proof is in the projects, not the follower count.

---

## Stat cards

<div align="center">

[![Yasaswi's GitHub stats](https://github-readme-stats.vercel.app/api?username=YasaswiAnjan&show_icons=true&theme=dark&hide_border=true)](https://github.com/YasaswiAnjan)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=YasaswiAnjan&layout=compact&theme=dark&hide_border=true)](https://github.com/YasaswiAnjan)

</div>

---

## Proof — what I built

### 1. Temporal Knowledge Graph for Emerging Research Gaps

A 7-component ML/NLP pipeline that builds yearly knowledge graphs from scientific papers, extracts entities and relations with SciBERT, and ranks unlinked concept pairs as likely future research gaps.

- **2,240 papers** in the submitted corpus — 1,400 NLP + 840 COVID-19
- **Semantic-only: 92.0% hit rate** vs structural-only: 20.0% — NLP 2021 cutoff, precision@75
- **Citation-velocity re-rank beats the fused baseline** at the NLP 2022 (72.0% vs 68.0%) and 2023 (61.3% vs 54.7%) cutoffs
- **IEEE Access paper — revise and resubmit**, Manuscript Access-2026-52720, Nov 2026
- Streamlit dashboard to explore the gaps

`SciBERT · NetworkX · FAISS · Node2Vec · SPECTER · Neo4j · Streamlit`

[→ github.com/YasaswiAnjan/Temporal-graph](https://github.com/YasaswiAnjan/Temporal-graph)

### 2. CRADT — Compute-Regularized Adaptive Depth Transformer

A transformer that chooses how many layers to use **per input**. Each layer has a sigmoid halting head, training adds a differentiable soft-depth penalty, and the model grows a new layer (warm-started) when learning stalls — instead of retraining from scratch.

- **94.0% on SST-2** · 100.0% on IMDB · 85.1% on Yelp Polarity — 3,000 examples each, *see caveat below*
- **0.421 ms / sample**, 441.2 MB peak GPU memory
- **Average depth 3.45 / 4 layers — 86% efficiency**, grew 2 → 4 layers at epochs 2 and 4
- 12-panel dashboard with loss curves, depth distribution, ablations, and accuracy-vs-compute

> ⚠️ Honest caveat, stated in the repo itself: evaluation uses the training split, so these accuracies are in-sample. The depth, latency, and growth numbers are the solid part.

`PyTorch · Hugging Face Transformers · Jupyter Notebook`

[→ github.com/YasaswiAnjan/CRADT](https://github.com/YasaswiAnjan/CRADT)

### 3. plytek — live site

A static site for a plywood and timberwood brand, shipped and live.

[→ plytek.vercel.app](https://plytek.vercel.app) · [→ github.com/YasaswiAnjan/plytek](https://github.com/YasaswiAnjan/plytek)

### Also built

- **[Enter-The-Matrix](https://github.com/YasaswiAnjan/Enter-The-Matrix)** — dependency-free HTML5 canvas digital-rain animation
- **CAL-QG / Questrix** — curriculum-grounded, RAG-enabled question generation engine (Python + FastAPI + MERN) — code on my machine, ask me for a demo

---

## Stack — only what the repos prove

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/YasaswiAnjan/Temporal-graph)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](https://github.com/YasaswiAnjan/CRADT)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://github.com/YasaswiAnjan/CRADT)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://github.com/YasaswiAnjan/plytek)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://github.com/YasaswiAnjan/plytek)
[![Shell](https://img.shields.io/badge/Shell-121011?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://github.com/YasaswiAnjan/Temporal-graph)

Six badges. Every one links to a repo that uses it. No wall of 40 logos.

---

## 📫 Get in touch

- **Email:** [yasawianjan@gmail.com](mailto:yasawianjan@gmail.com)
- **GitHub:** [@YasaswiAnjan](https://github.com/YasaswiAnjan)

*If you're hiring, collaborating on research, or just want to talk NLP — my inbox is open.*
