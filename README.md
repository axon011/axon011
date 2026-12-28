<h1 align="center">Aravind Pradeep</h1>

<p align="center">
  <b>AI Engineer</b>: retrieval systems, agent pipelines, and the evaluation harnesses that keep them honest.
</p>

<p align="center">
  <a href="https://aravindpradee.me"><img src="https://img.shields.io/badge/Portfolio-aravindpradee.me-1A568E?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://linkedin.com/in/aravind-pradeepmadathinal"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="https://aravindpradee.me/#contact"><img src="https://img.shields.io/badge/Contact-aravindpradee.me-EA4335?style=flat-square&logo=gmail&logoColor=white" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Based_in-Cottbus,_Germany-informational?style=flat-square" />
  <img src="https://img.shields.io/badge/Available-full--time_from_Feb_2027-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Languages-EN%20C1%20·%20DE%20B1-lightgrey?style=flat-square" />
</p>

---

## Currently

| Now | Finishing | Looking for |
|---|---|---|
| Technical Lead & AI Engineer at a pre-seed startup (since June 2026). Side work: RAG, agents and the eval and observability layers underneath. | M.Sc. AI at BTU Cottbus-Senftenberg (expected Feb 2027). Thesis: *Content-Aware ViT Optimization on Edge Devices*. | AI / ML / LLM Engineer roles across Germany. **Available full-time from February 2027. Open to relocate.** |

---

## Publications

**[Fusion: A Framework for Unified Sequential Token Adaptation in Vision Transformers](https://arxiv.org/abs/2607.02612)**
Aravind Pradeep, Samira Nazari, Mahdi Taheri, Christian Herglotz · Presented at Euromicro DSD 2026 · arXiv:2607.02612 [cs.CV] · July 2026

Staged token merging, early exit and pruning for adaptive ViT inference. On ImageNet-1k with DeiT-S the balanced setting loses 0.09 pp top-1 for 31.8% fewer FLOPs; the power-save setting gives an estimated 48% less inference energy (an analytical estimate from the FLOPs profile). Code: [`fusion-vit`](https://github.com/axon011/fusion-vit). · [Talk](https://www.youtube.com/watch?v=fZLU2UiiV9k)

---

## What I actually build

Most of my work sits on one pipeline: **get the right context in, keep the model honest, prove it with numbers.**

```mermaid
flowchart LR
  A[Documents / streams] --> B[Hybrid + graph retrieval]
  B --> C[Agent orchestration]
  C --> D[Grounded, cited answers]
  B -.measured by.-> E[Eval harness]
  C -.traced by.-> F[Observability]
  E -.regressions.-> B
  F -.cost & latency.-> C
```

| Layer | Repos |
|---|---|
| Retrieval | [`rag-eval-system`](https://github.com/axon011/rag-eval-system) · [`graphrag-agent`](https://github.com/axon011/graphrag-agent) · [`graphrag-studio`](https://github.com/axon011/graphrag-studio) |
| Agents | [`multi-agent-pipeline`](https://github.com/axon011/multi-agent-pipeline) · [`resume-tailor-public`](https://github.com/axon011/resume-tailor-public) |
| Training and research | [`llm-fine-tuning`](https://github.com/axon011/llm-fine-tuning) · [`Multilingual-News-NLP-Pipeline`](https://github.com/axon011/Multilingual-News-NLP-Pipeline) · [`fusion-vit`](https://github.com/axon011/fusion-vit) |
| Ops | [`llm-gateway`](https://github.com/axon011/llm-gateway) · [`llmops-dashboard`](https://github.com/axon011/llmops-dashboard) |
| Optimization | [`windfarm-planner`](https://github.com/axon011/windfarm-planner) (case study) |
| Live apps | [`german-tutor`](https://github.com/axon011/german-tutor) → [tutor.aravindpradee.me](https://tutor.aravindpradee.me) |

---

## Selected projects

<sub>Twelve repos, one entry each. Every number is from a committed run or result file in that repo, with its sample size; open the repo for the limits.</sub>

<details>
<summary><b>windfarm-planner</b> · <i>case study</i>: weather-aware scheduler for a 12-turbine build, 48 campaigns priced against 19 years of synthetic hourly wind</summary>

<br/>

`Python` · `NumPy` · `pandas` · `Pydantic` · `FastAPI` · `Optimization`

Crane lifts can't be paused, have wind limits, and must fit working hours. Scoring 48 candidate campaigns against a synthetic wind series turns weather delay into a priced risk: **€5.59M → €3.56M expected cost, 189 → 64 days** across 19 weather-years. The plan is chosen and scored on the same 19 years, so this is in-sample, not held out. The scheduling maths stays deterministic; the LLM handles only the human edges.

</details>

<details>
<summary><b>graphrag-agent</b> — multi-hop answers by traversing a built knowledge graph, with citations</summary>

<br/>

`Python` · `networkx` · `Docker`

Builds a typed, deduplicated knowledge graph from a corpus via LLM entity/relation extraction, then answers with **k-hop subgraph retrieval** — following explicit relationships rather than chunk-embedding similarity alone. Aimed at multi-document, relationship-spanning questions. **The multi-hop gain over flat RAG has not been measured yet** (its README says so). LLM backend is pluggable across Claude, Codex and Gemini CLI providers, with tests over graph construction and retrieval.

</details>

<details>
<summary><b>graphrag-studio</b> — full-stack app: upload docs, watch the graph build, chat over it</summary>

<br/>

`Next.js` · `TypeScript` · `React` · `FastAPI`

Upload documents, build the knowledge graph, view it as an interactive force graph, and ask questions with k-hop retrieval and cited answers. A Next.js front end over a FastAPI backend wrapping the `graphrag-agent` package. Early stage: parts of its README (agent crew, MCP tools, persistence) describe plans that are not in the code yet.

</details>

<details>
<summary><b>rag-eval-system</b>: hybrid BM25 + dense + RRF retrieval, measured on a public benchmark</summary>

<br/>

`Qdrant` · `RAGAs` · `MLflow` · `BM25` · `FastAPI`

Dense embeddings + BM25 + Reciprocal Rank Fusion, scored on BEIR SciFact (5,183 abstracts, 300 queries, one run): **nDCG@10 0.690** [0.647, 0.729] for hybrid, against 0.652 for BM25 and 0.645 for dense. Query rewrite by a 3B model lowers it to 0.627, so rewrite is off by default. On 50 claims, verdict accuracy is 0.76 with no judge and faithfulness is 0.85 from one judge (Claude Sonnet), using a small local generator (llama3.2:3b). A CI check fails if BM25 or hybrid drops by more than 0.01. One dataset, scored on whole abstracts; latency was not remeasured, and the cache is an exact-match key, not a semantic one.

</details>

<details>
<summary><b>multi-agent-pipeline</b> — Planner → Researcher → Writer → Critic on LangGraph, question to sourced report</summary>

<br/>

`LangGraph` · `CrewAI` · `FastAPI` · `Docker`

A four-role pipeline (Planner, Researcher, Writer, Critic) on LangGraph, with a CrewAI engine as an alternative. A router picks sources per question (arXiv, Wikipedia, GitHub, web search). On 8 held-out topics it found useful sources for **85% of 40 questions at 1.93 searches per question** (one run, judged by the same model family). The Critic checks every sentence against its cited source passage and repairs failures in up to 2 rounds. A research brief went from 240 s to 44 s median and from $0.63 to $0.17 per run (API-equivalent prices; partly because it now plans 3 questions instead of 5); tests grew from 66 to 174. Reports are about 450 words. Async FastAPI, Docker, GitHub Actions. **Not deployed yet**: the Cloud Run setup is code only.

</details>

<details>
<summary><b>llm-fine-tuning</b> — QLoRA Qwen2-0.5B extracting structured JSON from job descriptions</summary>

<br/>

`QLoRA` · `PEFT` · `Qwen2-0.5B` · `PyTorch`

Fine-tuned Qwen2-0.5B (4-bit NF4, LoRA rank 16 / alpha 32 on attention projections) to extract structured JSON from job descriptions. On a **10-example test set** it returned valid JSON 10 of 10 times (base model: 3 of 10), and matched 70% or more on 4 of 7 text fields (mean 0.61; skills and salary are weak). Half credit for substring matches. 28 training examples, about 4 minutes on a 4 GB GPU. The adapter is not published and the notebooks have not been run; treat it as a small experiment.

</details>

<details>
<summary><b>llmops-dashboard</b> — self-hosted tracing of latency, tokens and cost per model call</summary>

<br/>

`FastAPI` · `React` · `PostgreSQL` · `Docker`

Stores latency, token counts and per-model cost in **your own PostgreSQL**, with a session explorer and a React + Recharts front end. Calls are recorded for its own `/chat` route (one provider); other vendors are price-table entries, and demo data is seeded. Multi-stage Docker build, 12 tests (pricing, routes, health checks). Known issue: model-name matching can price a mini model as the full one.

</details>

<details>
<summary><b>Multilingual-News-NLP-Pipeline</b> — Whisper → NER → event classification → summary, on a 4 GB GPU</summary>

<br/>

`Whisper` · `Transformers` · `NER` · `FastAPI`

Whisper ASR, NER on German text, fine-tuned event classification, translation and summarization in one pipeline that fits a single 4 GB GPU. NER scored **13 F1 points above a naive translate-first baseline** on 200 sentences; the speech check is 15 synthesised clips, not real recordings. Numbers are single local runs.

</details>

<details>
<summary><b>llm-gateway</b>: async FastAPI proxy that traces and prices every LLM call</summary>

<br/>

`FastAPI` · `Langfuse` · `SQLite` · `Docker`

One Langfuse trace per call using the provider's own token counts, cost priced from a dated per-model list into a SQLite usage ledger (a model with no price gets `null`, never a guess). Groq and Gemini providers, SSE streaming, bearer auth, size limits. 21 tests, no network. One recorded call cost $0.00005 on list prices (free tier in practice). Guardrails, prompt A/B tests and an LLM judge are roadmap only, and no public app calls it yet.

</details>

<details>
<summary><b>fusion-vit</b>: code and checkpoint for the FUSION paper (merge, exit and prune in one fixed order)</summary>

<br/>

`PyTorch` · `timm` · `DeiT-S`

The three merge routers cost 1,155 parameters; the two exit heads add about 2.13M. A committed notebook run on 3,520 ImageNet validation images shows 80.45 → 80.37 top-1 (−0.09 pp, about 3 images, within noise) at 32.4% FLOPs saved. The power-save and full 50k-image figures are the paper's, not regenerated here.

</details>

<details>
<summary><b>resume-tailor-public</b>: CLI that tailors résumé + cover letter and self-checks before the PDF</summary>

<br/>

`Python` · `LLM agents` · `LaTeX` · `CLI`

A multi-stage LLM pipeline that rewrites a résumé and cover letter against a specific job description, then audits its own output with claim-backing, banned-claim and omission checks **before LaTeX compiles**. 172 tests. The repo is public; your own profile data lives in one gitignored folder. The claim check is a fixed term list, so it catches less than a full audit would.

</details>

<details>
<summary><b>german-tutor</b> · <i>live at <a href="https://tutor.aravindpradee.me">tutor.aravindpradee.me</a></i> — AI German tutor that builds your curriculum from your own mistakes</summary>

<br/>

`Next.js` · `TypeScript` · `SSE streaming` · `Zod` · `Tailwind`

Every error made in live conversation is logged and turned into drills. Two agents per turn: the tutor's reply **streams immediately** while a parallel corrector annotates exact error spans (Zod-validated JSON). 44 guided CEFR lessons (A1→B2) plus a 40-rule grammar reference, and the "practice today" recommender is a decay-weighted formula, not an LLM. Model calls go through one provider seam (Groq in the deployment, Gemini kept as a fallback). The LLM routes have no rate limit yet.

</details>

---

## Numbers

| | |
|---|---|
| **0.690** | RAG search score (nDCG@10) on the public SciFact benchmark, 300 queries, one run (BM25 alone 0.652) |
| **13 F1 points** | NER gain over a naive translate-first baseline, 200 sentences |
| **10 / 10** | valid JSON from the fine-tuned extractor on a 10-example test set |
| **31.8%** | fewer FLOPs for 0.09 pp top-1 (DeiT-S, ImageNet-1k, paper) |
| **€5.59M → €3.56M** | wind-farm case study, 19 synthetic weather-years, in-sample |
| **4 GB** | the GPU most of the above had to fit on |

---

## Experience

**Technical Lead & AI Engineer** · pre-seed startup (circular fashion marketplace), Germany · *Jun 2026 – now*
Technical side of a peer-to-peer second-hand fashion marketplace: system design, AI vendor selection and cost planning, task planning for the team. Designed the AI trust pipeline (append-only signals record per listing, versioned rules engine, seller-risk scorecard, human review queue).

**AI Engineer** · Perinet GmbH · Cottbus · *Jul 2024 – May 2026*
Python and Go services linking LLM workflows to real-time MQTT streams, with FastAPI, Docker/Kubernetes and CI/CD. Led containerization of the AI platform and owned RAG evaluation and model benchmarking (retrieval speed vs generation quality across variants).

**Software Engineer Trainee** · Cognizant · India · *Oct 2021 – May 2022*
Mainframe applications (COBOL, JCL, DB2) in agile sprints across enterprise banking systems.

---

## Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

**Agents & retrieval**: LangGraph · LangChain · CrewAI · RAG · GraphRAG · structured outputs (Pydantic) · tool use / function calling

**Evaluation & LLMOps**: RAGAs · MLflow · Langfuse · LLM-as-Judge

**ML & NLP**: PyTorch · Hugging Face Transformers · QLoRA / PEFT · embeddings · NER · computer vision · explainable ML

**Data & infra**: Qdrant · ChromaDB · PostgreSQL · REST / gRPC · MQTT

---

## Research

**M.Sc. Artificial Intelligence** · BTU Cottbus-Senftenberg, thesis phase
*Content-Aware ViT Optimization on Edge Devices* — pruning, quantization and benchmarking to reduce Vision Transformer compute without giving up accuracy. Focus areas: machine learning, computer vision, explainable ML, data mining. First-author paper out of this line of work: [Fusion (arXiv:2607.02612)](https://arxiv.org/abs/2607.02612).

---

## Recently shipped

<!--AUTO:START-->
| Repo | What changed | Language | Last push |
|---|---|---|---|
| [`windfarm-planner`](https://github.com/axon011/windfarm-planner) | Weather-constrained scheduler for a 12-turbine wind-farm build: determi… | Python | today |
| [`multi-agent-pipeline`](https://github.com/axon011/multi-agent-pipeline) | Multi-agent research and report generation system using LangGraph state… | Python | 10d ago |
| [`job-search-toolkit`](https://github.com/axon011/job-search-toolkit) | Automate a job search: scan boards + Telegram, filter roles, and gate J… | Python | 15d ago |
| [`llm-fine-tuning`](https://github.com/axon011/llm-fine-tuning) | QLoRA fine-tune of Qwen2-0.5B for structured job-description extraction… | Python | 15d ago |
| [`Multilingual-News-NLP-Pipeline`](https://github.com/axon011/Multilingual-News-NLP-Pipeline) | Whisper speech-to-text, German NER, event classification and summarizat… | Python | 16d ago |

<sub>Refreshed automatically · 28 Dec 2026</sub>
<!--AUTO:END-->

---

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/axon011/axon011/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/axon011/axon011/output/snake-light.svg" />
  <img alt="Contribution grid animation" src="https://raw.githubusercontent.com/axon011/axon011/output/snake-dark.svg" />
</picture>

---

<p align="center">
  <b>Available full-time from February 2027. Open to AI / ML / LLM Engineer roles across Germany and to relocation.</b><br/>
  <a href="https://aravindpradee.me/#contact">Contact</a> ·
  <a href="https://aravindpradee.me">aravindpradee.me</a> ·
  <a href="https://linkedin.com/in/aravind-pradeepmadathinal">LinkedIn</a>
</p>
