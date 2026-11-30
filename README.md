<h1 align="center">Hey <img src="https://raw.githubusercontent.com/SP-XD/SP-XD/refs/heads/main/images/Developer.gif" height="30px" width="30px"> I'm yasaswianjan</h1>

<img src="https://i.pinimg.com/originals/42/b4/22/42b4229a9ec3145edaa895b2415dd720.gif" alt="Banner" width="100%" />

## 📌 About Me
- 🎓 ML & NLP student, researcher and builder — I turn research ideas into working systems.
- 🤖 Currently learning agentic AI: how LLM agents break down a goal, choose and call tools, keep context across steps, and check their own work before handing back an answer.
- 🧠 Building with temporal knowledge graphs, adaptive-depth Transformers and RAG-based question generation.
- 📫 Open to research collaborations and conversations about NLP — reach me below.

## 🚀 Featured Project

<p align="center">
  <a href="https://github.com/YasaswiAnjan/Temporal-graph"><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /></a>
  <a href="https://github.com/YasaswiAnjan/Temporal-graph"><img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /></a>
  <a href="https://github.com/YasaswiAnjan/Temporal-graph"><img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face Transformers" /></a>
  <a href="https://github.com/YasaswiAnjan/Temporal-graph"><img src="https://img.shields.io/badge/NetworkX-1271A6?style=flat-square&logo=networkx&logoColor=white" alt="NetworkX" /></a>
  <a href="https://github.com/YasaswiAnjan/Temporal-graph"><img src="https://img.shields.io/badge/FAISS-1E90FF?style=flat-square" alt="FAISS" /></a>
  <a href="https://github.com/YasaswiAnjan/Temporal-graph"><img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" /></a>
</p>

<h3 align="center"><a href="https://github.com/YasaswiAnjan/Temporal-graph">Temporal Knowledge Graph Embedding for Emerging Research Gap Detection</a></h3>

> A 7-component ML/NLP pipeline that discovers emerging research gaps in scientific literature — from raw paper corpora to an interactive explorer.

- 📚 **Data** — collects papers from ACL Anthology, arXiv and Semantic Scholar: NLP (2018–2024, 2,800 papers) and COVID-19 (2019–2024, 1,200 papers).
- 🧠 **Extraction** — SciBERT NER + relation extraction over the sampled corpora (with a 3-model comparison branch: SciBERT / RoBERTa / PubMedBERT).
- 🕸️ **Temporal graphs** — six cutoff-local NetworkX graphs built per domain and reviewer cutoff.
- 🔢 **Embeddings & ranking** — Node2Vec structural + SPECTER semantic embeddings, fused similarity and FAISS gap ranking, followed by citation-weighted velocity reranking.
- ✅ **Validation** — retrospective post-cutoff checks and strict-hit evaluation across all cutoffs.
- 📊 **Dashboard** — a Streamlit app to explore ranked gaps, the graph timeline and validation results.

📄 **Paper:** IEEE Access format (`paper_with_equations.tex` in the repo) · 🔗 **[View the code](https://github.com/YasaswiAnjan/Temporal-graph)**

## 🧩 Other Projects

| Project | What it is | Built with |
| :--- | :--- | :--- |
| **[CRADT](https://github.com/YasaswiAnjan/CRADT)** | Compute-Regularized Adaptive Depth Transformer — per-sample halting, a differentiable compute penalty and warm-started layer growth | PyTorch · Hugging Face Transformers |
| **[CAL-QG / Questrix](https://github.com/YasaswiAnjan)** | A curriculum-grounded, RAG-enabled question generation engine with difficulty-controlled question banks and a quiz UI (code local, demo on request) | Python · FastAPI · Groq LLM · React |
| **[hallucination-detector](https://github.com/YasaswiAnjan/hallucination-detector)** | Two-signal hallucination detector (semantic inconsistency + internal logit entropy) with a reproducible Colab benchmark; measured evaluation found no signal above the always-factual baseline | Python · PyTorch · Transformers · scikit-learn |
| **[plytek](https://plytek.vercel.app)** | A live site for a plywood and timberwood brand | HTML · CSS |
| **[Enter-The-Matrix](https://github.com/YasaswiAnjan/Enter-The-Matrix)** | A dependency-free HTML5 canvas digital-rain animation | Canvas · JavaScript |

- **CRADT** reports 94.0% SST-2, 100.0% IMDB and 85.1% Yelp at 0.421 ms/sample, averaging 3.45 of 4 layers — *note: those accuracies are measured on the training split, so they are in-sample; the depth and latency figures are the reliable part.*
- **CAL-QG / Questrix** runs as three local services (frontend, API and AI service) with retry/backoff around the LLM rate limit; difficulty labels are title-case (`Easy` / `Medium` / `Hard`).

## 🔗 Connect with Me
<p align="center"><a href="https://github.com/YasaswiAnjan" target="_blank"><img src="https://raw.githubusercontent.com/gauravghongde/social-icons/9d939e1c5b7ea4a24ac39c3e4631970c0aa1b920/SVG/Color/Github.svg" alt="GitHub" width="40" height="40" style="margin: 0 8px;"/></a> <a href="mailto:yasawianjan@gmail.com" target="_blank"><img src="https://raw.githubusercontent.com/gauravghongde/social-icons/9d939e1c5b7ea4a24ac39c3e4631970c0aa1b920/SVG/Color/Gmail.svg" alt="Gmail" width="40" height="40" style="margin: 0 8px;"/></a></p>

<div align="center">
  <!---->
</div>

<p align="center"><sub>yasaswianjan</sub></p>

<p align="center"><sub>yasaswianjan · <a href="https://www.gitskins.com/readme-generator?template=community-data-science-5h56">Data Science</a> template by <a href="https://www.gitskins.com/creators/Jyotirmay-ai">@Jyotirmay-ai</a> · generated with <a href="https://www.gitskins.com/readme-generator">GitSkins</a></sub></p>
