<picture>
  <source media="(max-width: 700px)" srcset="./assets/shiverion-signal-mobile.svg">
  <img src="./assets/shiverion-signal-desktop.svg" width="100%" alt="Muhammad Iqbal Hilmy Izzulhaq — building evidence-first agentic AI, retrieval systems, and applied machine learning products">
</picture>

<h1 align="center">AI systems that can show their work.</h1>

<p align="center">
  I build agent tools, evaluation pipelines, and production AI products —<br>
  with the evidence, constraints, and failure boundaries documented beside the result.
</p>

<p align="center">
  <a href="https://shiverion.com/"><img alt="Portfolio" src="https://img.shields.io/badge/PORTFOLIO-SHIVERION.COM-0B1220?style=for-the-badge&amp;logo=safari&amp;logoColor=67E8F9"></a>
  <a href="https://github.com/Shiverion"><img alt="GitHub" src="https://img.shields.io/badge/GITHUB-SHIVERION-0B1220?style=for-the-badge&amp;logo=github&amp;logoColor=F8FAFC"></a>
  <a href="https://www.linkedin.com/in/izzulhaq-iqbal/"><img alt="LinkedIn" src="https://img.shields.io/badge/LINKEDIN-CONNECT-0B1220?style=for-the-badge&amp;logo=linkedin&amp;logoColor=60A5FA"></a>
  <a href="https://medium.com/@miqbal.izzulhaq"><img alt="Medium" src="https://img.shields.io/badge/MEDIUM-READ-0B1220?style=for-the-badge&amp;logo=medium&amp;logoColor=F8FAFC"></a>
  <a href="https://openreview.net/forum?id=46hzq45LPE"><img alt="VerdictBench preprint on OpenReview" src="https://img.shields.io/badge/OPENREVIEW-PREPRINT-0B1220?style=for-the-badge&amp;logo=openreview&amp;logoColor=A78BFA"></a>
  <a href="https://orcid.org/0009-0009-6482-1899"><img alt="ORCID" src="https://img.shields.io/badge/ORCID-0009--0009--6482--1899-0B1220?style=for-the-badge&amp;logo=orcid&amp;logoColor=A6CE39"></a>
</p>

<p align="center">
  <samp>
    <a href="#about">ABOUT</a> ·
    <a href="#selected-work">SELECTED WORK</a> ·
    <a href="#selected-writing">WRITING</a> ·
    <a href="#how-this-index-is-curated">DEPTH GUIDE</a> ·
    <a href="#project-index">PROJECT INDEX</a> ·
    <a href="#capabilities">CAPABILITIES</a> ·
    <a href="#connect">CONNECT</a>
  </samp>
</p>

<p align="center"><sub>Index reviewed 2026-12-25</sub></p>

---

## About

I'm **Muhammad Iqbal Hilmy Izzulhaq** (`@Shiverion`), an AI engineer and data scientist working where **agents, retrieval, evaluation, and product engineering** meet.

My work ranges from Indonesian legal-document research and bioinformatics evidence triage to MCP tool servers, real-time voice products, fine-tuned language models, and leakage-safe forecasting. The common thread is simple: define the decision clearly, make the system's boundaries visible, and measure whether it works.

> **Working principle:** AI should know its limits, show its evidence, and earn its place in a real workflow.

| Measured outcome | Where it comes from |
| ---: | --- |
| **300 human-reviewed QA pairs** | [VerdictBench](https://github.com/Shiverion/VerdictBench-LCvsRAG) |
| **16–25× lower cost** for Dense RAG in the evaluated setup | [VerdictBench preprint](https://openreview.net/forum?id=46hzq45LPE) |
| **33,983 rows audited · 224 cross-condition genes** | [T-cell Evidence Workbench](https://github.com/Shiverion/t-cell-evidence-workbench) |
| **40% → 73.5% valid SQL** after QLoRA fine-tuning | [Text2SQL fine-tuning](https://github.com/Shiverion/text2sql-finetuning) |
| **98% less memory · up to 100× faster** under benchmarked workloads | [Dataframe benchmark case study](https://shiverion.com/projects/dataframe-benchmark) |
| **384-match chronological backtest** across six World Cup windows | [World Cup 2026 engine](https://github.com/Shiverion/ml-world-cup-prediction) |
| **Caught an eval bug hiding 45% of true FD002 error** | [AeroRUL](https://github.com/Shiverion/AeroRUL) |
| **Retracted its own headline finding after a null-model test (p≈0.005)** | [HealthReach Indonesia](https://github.com/Shiverion/HealthReach-Indonesia) |
| **+5.89pp fire-to-forest-loss association, explicitly non-causal** | [Indonesia Wildfire Analysis](https://fire-research.shiverion.com) |
| **10/10 cases in the deployed demo** | [SouthCity AI Data Query Assistant case study](https://shiverion.com/projects/southcity-ai-data-query-assistant) |

## Selected work

These projects lead because their artifacts expose either the judgment behind an evaluation or the operational depth of a shipped system: how the problem was framed, which constraints mattered, what was measured, or what a sustained workflow required.

### 01 / [VerdictBench](https://github.com/Shiverion/VerdictBench-LCvsRAG)

`RESEARCH & EVALUATION` · `LEVEL 4 — EXTENSIVE` · `PUBLIC REPO + PREPRINT`

Long Context, Dense RAG, and Multi-Stage RAG evaluated on Indonesian Constitutional Court verdicts. The work contributes a 50-verdict, 300-question human-reviewed benchmark and reports quality, cost, and failure behavior rather than treating retrieval architecture as a foregone conclusion.

**Evidence:** no statistically significant faithfulness difference was observed between Long Context and Dense RAG on gold evidence in the reported comparison; Dense RAG cost 16–25× less in that setup.<br>
**Public timeline:** 2026-03-19 → 2026-06-27 · [Repository ↗](https://github.com/Shiverion/VerdictBench-LCvsRAG) · [Preprint ↗](https://openreview.net/forum?id=46hzq45LPE) · [Zenodo ↗](https://zenodo.org/records/21002726)

### 02 / [ITN Ops MCP Server](https://shiverion.com/projects/itn-ops-mcp)

`AGENT SYSTEMS / OPERATIONS` · `NOT SCORED` · `PRIVATE SOURCE · NO PUBLIC DEMO`

A separate deployed OAuth 2.1 MCP service for ITN operations. Seven viewer-scoped read-only tools query internal registers; proposed writes require Google sign-in and explicit approval, then appear in the audit log. Live reads and a write/audit/undo path were verified. The service source, connector access, and production records remain private; newer delete-and-restore actions are excluded until their live path is verified.

**Evidence:** live read, approval-gated write, audit record, and undo checked · seven read-only tools · no adoption or time-saved claim.<br>
**Case study:** [ITN Ops MCP Server](https://shiverion.com/projects/itn-ops-mcp)

### 03 / [ITN Ops Dashboard](https://github.com/Shiverion/itn-ops-dashboard)

`PRODUCTION AI / OPERATIONS` · `LEVEL 4 — EXTENSIVE` · `LIVE DEMO + PUBLIC REPO · PRODUCTION RECORDS PRIVATE`

The operations dashboard I built for PT Internasional Teknik Nusantara, an Indonesian EPC contractor: revenue, invoices, projects, tenders, certificates, taxes, and contracts in one phone-friendly workspace, with Google Sheets kept as the system of record. The server reads and writes Google Workspace as the signed-in viewer, every edit and deletion is audited, and the AI advisor runs with no tools and human review of any drafted record. The production data and knowledge pipeline are private; a public stakeholder demo runs the same business rules on a fictional company.

**Evidence (inspectable):** documented security model and architecture trade-offs in the public repository · eight operational areas · shared, tested business-logic module reused by the server and the demo · formula-safe writes, hash-pinned CSP, no-tools AI.<br>
**Not claimed here:** adoption or time-saved figures — production use is internal to the company and is not independently verifiable from public artifacts.<br>
**Public timeline:** 2026-10-03 → 2026-10-06 · [Live demo ↗](https://itnops.shiverion.com) (demo login) · [Repository ↗](https://github.com/Shiverion/itn-ops-dashboard) · [Case study ↗](https://shiverion.com/projects/itn-ops-dashboard)

### 04 / [T-cell Evidence Workbench](https://github.com/Shiverion/t-cell-evidence-workbench)

`BIOINFORMATICS & EVIDENCE TRIAGE` · `LEVEL 4 — EXTENSIVE` · `LIVE + PUBLIC REPO`

An analyst workbench for registered source-QC triage of primary-human CD4+ T-cell CRISPRi Perturb-seq results. A deterministic pipeline keeps every eligibility gate and ranking component inspectable, while the web interface connects candidate exploration, gene dossiers, evidence graphs, robustness scenarios, and finding cards to artifact provenance.

**Evidence:** 33,983 perturbation-condition rows audited · six registered source-QC gates · 1,652 eligible rows · 224 genes passing all gates across three conditions.<br>
**Public timeline:** 2026-07-29 → 2026-07-29 · [Video overview ↗](https://drive.google.com/file/d/1c9wvq_Cp6V_RtU8KsLnrK1jHoRi_1T8e/view) · [Live workbench ↗](https://tcell-evidence.shiverion.com/) · [Repository ↗](https://github.com/Shiverion/t-cell-evidence-workbench) · [Case study ↗](https://shiverion.com/projects/t-cell-evidence-workbench)

### 05 / [AeroRUL](https://aerorul.shiverion.com/)

`APPLIED ML / MLOPS` · `LEVEL 4 — EXTENSIVE` · `LIVE + PUBLIC REPO`

A full-pipeline turbofan-engine Remaining Useful Life system: condition-aware feature engineering, a five-model comparison (XGBoost, LSTM, TCN, Transformer, Weibull AFT survival) with a per-subset champion, split conformal prediction intervals, and a FastAPI + React dashboard shipped either backend-free or against a live API. A real evaluation bug — scoring against the capped training label instead of true RUL — is caught, explained, and fixed with before/after numbers rather than hidden.

**Evidence:** 5 models compared identically across 4 CMAPSS subsets · RMSE 16.0–28.3 · calibrated conformal intervals · a documented, fixed evaluation bug.<br>
**Public timeline:** 2026-08-11 → 2026-08-11 · [Live fleet dashboard ↗](https://aerorul.shiverion.com/) · [Repository ↗](https://github.com/Shiverion/AeroRUL)

### 06 / [HealthReach Indonesia](https://github.com/Shiverion/HealthReach-Indonesia)

`GEOSPATIAL DATA ANALYSIS / DISASTER RESEARCH` · `LEVEL 4 — EXTENSIVE` · `PUBLIC REPO + PREPRINT`

An independent replication and extension of a KEMRI-Wellcome/Oxford disaster-accessibility methodology (Macharia et al., Kenya), applied to the real, documented January 2021 South Kalimantan flood using Sentinel-1 SAR-derived extent rather than a static hazard-risk proxy. Four rounds of external review found and fixed eleven issues; the most rigorous of them — a randomization null model built to strengthen a network-topology "chokepoint" finding — strongly contradicted it instead, and the project retracted the finding outright rather than reframing it. Now archived as a Zenodo preprint (v0.3.1).

**Evidence:** 365 facilities (corrected from a 4x undercount) · a chronic 17.2pp accessibility gap that widens to 19.6pp under the real flood, with a hazard-risk proxy shown to overstate that widening 1.7-2.6x · a headline finding tested against a 200-trial null model and retracted (p≈0.005, wrong direction) · a separate pathing bug found and fixed along the way (severe-scenario disconnection corrected from a buggy 94.0%/74.0% to 68.6%/51.6%).<br>
**Public timeline:** 2026-08-11 → 2026-08-19 · [Preprint (Zenodo) ↗](https://doi.org/10.5281/zenodo.22004183) · [Manuscript ↗](https://github.com/Shiverion/HealthReach-Indonesia/blob/master/docs/manuscript.md) · [Robustness Checks ↗](https://github.com/Shiverion/HealthReach-Indonesia/blob/master/docs/robustness_checks.md) · [Repository ↗](https://github.com/Shiverion/HealthReach-Indonesia)

### 07 / [Indonesia Wildfire Analysis](https://fire-research.shiverion.com)

`GEOSPATIAL RESEARCH & EVALUATION` · `LEVEL 4 — EXTENSIVE` · `LIVE REPORT · PUBLIC REPO`

A gated, reproducible Kalimantan wildfire research program built to make supported evidence useful without promoting descriptive hotspots into claims about people, intent, ownership, legality, profit, plantation conversion, or government performance. Frozen registrations, exact matched opportunity sets, deterministic quality gates, and coordinate-free reporting keep the design and its limits inspectable.

**Evidence:** 7,138 complete exact matched sets · a +5.89 percentage-point association between fire detection and losing at least 10% of pre-index natural forest within one year (95% CI: +4.52 to +7.25) · 41.4% incomplete support and a positive +2.31pp pre-exposure negative control, so the result is explicitly non-causal · an inconclusive registered peat-by-dryness interaction (OR 0.866, p=0.209).<br>
**Public timeline:** 2026-08-23 → 2026-08-29 · [Live evidence report ↗](https://fire-research.shiverion.com) · [Repository ↗](https://github.com/Shiverion/indonesia-wildfire-analysis)

### 08 / [World Cup 2026 Prediction Engine](https://github.com/Shiverion/ml-world-cup-prediction)

`APPLIED ML` · `LEVEL 4 — EXTENSIVE` · `PUBLIC REPO`

A probability-first forecasting pipeline with time-aware features, rolling backtests, proper scoring rules, and Monte Carlo propagation through the official 48-team format.

**Evidence:** 384 chronologically held-out matches · 56.0% accuracy · 0.973 log loss · all 495 bracket assignments implemented.<br>
**Public timeline:** 2026-06-18 → 2026-07-20 · [Live demo ↗](https://ml-world-cup-prediction-2026.streamlit.app/) · [Repository ↗](https://github.com/Shiverion/ml-world-cup-prediction) · [Case study ↗](https://shiverion.com/projects/world-cup-prediction)

### 09 / [Text2SQL Fine-tuning](https://github.com/Shiverion/text2sql-finetuning)

`LLM EVALUATION` · `LEVEL 3 — SUBSTANTIAL` · `PUBLIC REPO + MODEL`

An end-to-end QLoRA pipeline for a ≤3B SQL model, evaluated by parsing and execution against real SQLite databases instead of examples that merely look plausible.

**Evidence:** valid SQL improved from 40% to 73.5%; execution accuracy moved from 14.0% to 15.5% across 200 BIRD-dev questions.<br>
**Public timeline:** 2026-06-21 → 2026-06-24 · [Repository ↗](https://github.com/Shiverion/text2sql-finetuning) · [Adapter ↗](https://huggingface.co/Shiverion/qwen2.5-coder-1.5b-bird-qlora)

### 10 / [Distill / Paprika](https://distill.shiverion.com)

`PRODUCTION AI` · `LEVEL 2 — FOCUSED` · `LIVE + PUBLIC CASE STUDY · PRIVATE SOURCE`

A paper-to-insights product that turns a PDF or paper URL into seven study and communication formats. The product surface includes audience controls, interactive learning modes, authentication, persistence, and credit enforcement.

**Evidence:** seven output types · PDF and URL input · Firebase auth · quotas and persistence.<br>
**Timeline:** private source; dates not inferred · [Live product ↗](https://distill.shiverion.com) · [Case study ↗](https://shiverion.com/projects/paprika)

## Selected writing

Recent articles connect remote sensing, environmental change, and disaster-access research to their evidence and limitations.

| Article | Published (UTC) | Read | Summary and thumbnail |
| --- | --- | ---: | --- |
| [When the Flood Came, Which Roads Still Led to Care?](https://shiverion.medium.com/when-the-flood-came-which-roads-still-led-to-care-5de93b2234fb) | 2026-10-11T19:08:39Z | 15 min | A South Kalimantan road-network model finds healthcare access disparities before the flood and a modest widening under event-specific disruption. A tested chokepoint explanation was withdrawn. [Thumbnail](https://shiverion.com/images/Articles/south-kalimantan-roads-to-care.webp) |
| [The First Clues to Flash Drought May Appear in Plants Before the Soil Looks Severely Dry](https://shiverion.medium.com/the-first-clues-to-flash-drought-may-appear-in-plants-before-the-soil-looks-severely-dry-116dcff76170) | 2026-10-11T18:11:45Z | 9 min | NASA ARSET training workflow comparing satellite photosynthesis indicators with modeled root-zone moisture across three agricultural regions; not an operational forecast. [Thumbnail](https://shiverion.com/images/Articles/flash-drought-plant-signals.webp) |
| [Fire and Forest Loss in Kalimantan: A Strong Signal, With an Important Caveat](https://shiverion.medium.com/fire-and-forest-loss-in-kalimantan-a-strong-signal-with-an-important-caveat-81118f34d57a) | 2026-10-11T17:46:03Z | 6 min | A +5.89 percentage-point adjusted association in 7,138 supported matched sets, bounded by a positive pre-fire difference and no causal attribution. [Thumbnail](https://shiverion.com/images/Articles/kalimantan-fire-forest-loss.webp) |
## How this index is curated

Projects are grouped by capability and ordered by **demonstrated depth**. Within a level, the order is editorial: strength of verifiable evidence, relevance to my current practice, and recent activity all matter.

| Level | Meaning | Signals used |
| --- | --- | --- |
| **Level 4 · Extensive** | Independently framed, evidence-led work | Custom problem framing or data; explicit evaluation; non-trivial trade-offs; failure, cost, security, or uncertainty analysis |
| **Level 3 · Substantial** | Integrated systems or rigorous implementations | Multiple working components plus deployment or operational constraints, or a rigorous implementation with credible validation |
| **Level 2 · Focused** | Complete, bounded builds | A useful implementation or analysis with narrower scope, differentiation, or evaluation evidence |
| **Level 1 · Exploratory** | Foundations and experiments | Coursework, reproduction, common reference patterns, or small reference-led prototypes that demonstrate a specific skill |
| **Not scored** | Inspectable context is insufficient | Listed for completeness when public artifacts do not expose enough decisions or results for a fair comparison |

The levels describe what the available artifacts demonstrate. They do **not** guess authorship, count lines of code, or claim whether AI assistance was used. Original evidence, domain judgment, human review, reproducible evaluation, integration depth, and meaningful impact raise a project's position. Generic API wrappers, standard course implementations, and unsupported outcome claims are intentionally ranked lower, even when the interface is polished. Private-source projects are scored only from inspectable live products or public case studies—not claims about inaccessible code.

**Timeline convention:** for public repositories, `start → update` means GitHub repository creation date → latest repository push date in UTC. Repository creation is a public-history proxy, not a claim about the first private day of work. Private-source dates are left blank rather than invented.

## Project index

### Research, evaluation & performance

| Project | Level | Public timeline | Evidence of depth | Access |
| --- | --- | ---: | --- | --- |
| **VerdictBench** | **4 · Extensive** | 2026-03-19 → 2026-06-27 | 300 human-reviewed legal QA pairs; comparative evaluation; cost and failure analysis | [Repo](https://github.com/Shiverion/VerdictBench-LCvsRAG) · [Preprint](https://openreview.net/forum?id=46hzq45LPE) |
| **Self-Care or Tone-Deaf? Beyond Sentiment in 5,832 YouTube Comments** | **3 · Substantial** | — | 5,832 source comments; 300-comment date-blinded LLM sample; critical labels rose 8.3%→75.2% while strict source engagement stayed 8.3%→8.4%; weak agreement, no human validation, and non-causal limits | [Case study](https://shiverion.com/projects/beyond-sentiment-youtube-study) · [Medium article](https://shiverion.medium.com/when-a-self-care-video-meets-a-national-crisis-what-happens-to-context-5b0b02b6ee47) · source private |
| **T-cell Evidence Workbench** | **4 · Extensive** | 2026-07-29 → 2026-07-29 | Registered source-QC contract, 33,983 audited rows, decomposable ranking, evidence graphs, robustness analysis, and artifact provenance | [Video](https://drive.google.com/file/d/1c9wvq_Cp6V_RtU8KsLnrK1jHoRi_1T8e/view) · [Live](https://tcell-evidence.shiverion.com/) · [Repo](https://github.com/Shiverion/t-cell-evidence-workbench) · [Case study](https://shiverion.com/projects/t-cell-evidence-workbench) |
| **Indonesia Wildfire Analysis** | **4 · Extensive** | 2026-08-23 → 2026-08-29 | Frozen registrations, exact matched opportunity sets, deterministic gates, registered sensitivities, and explicit causal limits | [Live evidence report](https://fire-research.shiverion.com) · [Repo](https://github.com/Shiverion/indonesia-wildfire-analysis) |
| **Text2SQL Fine-tuning** | **3 · Substantial** | 2026-06-21 → 2026-06-24 | QLoRA, three ablations, and execution-based evaluation on 200 BIRD-dev questions | [Repo](https://github.com/Shiverion/text2sql-finetuning) · [Adapter](https://huggingface.co/Shiverion/qwen2.5-coder-1.5b-bird-qlora) |
| **Pandas vs Polars vs DuckDB** | **3 · Substantial** | 2026-02-13 → 2026-02-13 | Reproducible performance and memory benchmark over 13.1M SUSENAS rows | [Repo](https://github.com/Shiverion/dataframe-engine-comparison) · [Case study](https://shiverion.com/projects/dataframe-benchmark) |

### Applied ML & analytical investigations

| Project | Level | Public timeline | Evidence of depth | Access |
| --- | --- | ---: | --- | --- |
| **AeroRUL** | **4 · Extensive** | 2026-08-11 → 2026-08-11 | Five-model comparison with per-subset champion selection, split conformal uncertainty, a served FastAPI + React system, and a documented, fixed evaluation bug | [Live](https://aerorul.shiverion.com/) · [Repo](https://github.com/Shiverion/AeroRUL) |
| **HealthReach Indonesia** | **4 · Extensive** | 2026-08-11 → 2026-08-19 | Real 2021 flood, Sentinel-1 SAR-derived extent; four review rounds fixed a 4x facility undercount and a pathing bug, and retracted a headline "chokepoint" finding after a null-model test contradicted it | [Preprint](https://doi.org/10.5281/zenodo.22004183) · [Manuscript](https://github.com/Shiverion/HealthReach-Indonesia/blob/master/docs/manuscript.md) · [Robustness Checks](https://github.com/Shiverion/HealthReach-Indonesia/blob/master/docs/robustness_checks.md) · [Repo](https://github.com/Shiverion/HealthReach-Indonesia) |
| **World Cup 2026 Prediction Engine** | **4 · Extensive** | 2026-06-18 → 2026-07-20 | Leakage-safe features, rolling backtests, proper scores, model registry, and full 48-team simulation | [Live demo](https://ml-world-cup-prediction-2026.streamlit.app/) · [Repo](https://github.com/Shiverion/ml-world-cup-prediction) · [Case study](https://shiverion.com/projects/world-cup-prediction) |
| **England vs France: Third-Place Match Analysis** | **4 · Extensive** | 2026-07-19 → 2026-07-20 | Multi-source comparison tests a claim, separates effort from control, and bounds the conclusion | [Repo](https://github.com/Shiverion/england-france-third-place-analysis) · [Report](https://github.com/Shiverion/england-france-third-place-analysis/blob/main/output/england_france_2026_third_place_insights_v2.md) |
| **Argentina Comeback Analysis** | **4 · Extensive** | 2026-07-10 → 2026-07-20 | Historical comparison population, leakage-safe modeling, counterfactual sensitivity, and evidence gates | [Snapshot](https://github.com/Shiverion/argentina-comeback-analysis/tree/c434dea2edc3fbf7ab124f5d88ed217f5396df8d) · [Report](https://github.com/Shiverion/argentina-comeback-analysis/blob/c434dea2edc3fbf7ab124f5d88ed217f5396df8d/results/analysis_report.md) |
| **Galaxy Morphology Classification** | **3 · Substantial** | 2025-12-20 → 2025-12-20 | ResNet18 classification with Grad-CAM and Integrated Gradients for scientific interpretability | [Repo](https://github.com/Shiverion/galaxy-morphology-classification) |
| **Telco Churn Analysis** | **2 · Focused** | 2025-02-13 → 2025-02-13 | Cost-aware model selection prioritizing false-negative risk; 93.7% recall reported | [Repo](https://github.com/Shiverion/Telco-Churn-Analysis) |
| **Airbnb Data Analysis** | **2 · Focused** | 2025-01-13 → 2025-01-14 | Bangkok listing analysis translated into pricing and revenue recommendations | [Repo](https://github.com/Shiverion/AirBnB-Data-Analysis) |

### Agent systems & developer tooling

| Project | Level | Public timeline | Evidence of depth | Access |
| --- | --- | ---: | --- | --- |
| **ITN Ops MCP Server** | **Not scored** | — | Deployed OAuth 2.1 service; seven viewer-scoped read-only tools; Google-authenticated approval page; live read/write/audit/undo verification; no adoption claim | [Case study](https://shiverion.com/projects/itn-ops-mcp) · source private · no public demo |
| **Coding Assistants MCP** | **Not scored** | — | Hosted read-only coding-analysis pilot for five CLI providers, with HTTP/stdio MCP, authenticated gateways, bounded tasks, and three-provider concurrency. The feature batch passed 32 server + 3 gateway tests; a separate 35-test concurrency suite passed. Live Codex, Claude Code, and Kimi calls ran together; calls over about 100 seconds remain unverified. | [Case study](https://shiverion.com/projects/coding-assistants-mcp) · source private · hosted connector owner-only · no public demo or repository |
| **Ledgerline: Governed Retail Banking Data Q&A** | **3 · Substantial** | — | Eight certified metrics over synthetic banking data; governed read-only queries show metric definitions, SQL, and trace; 173 automated tests | [Live](https://ledgerline.shiverion.com/) · [Case study](https://shiverion.com/projects/ledgerline) · source private |
| **SouthCity AI Data Query Assistant** | **3 · Substantial** | 2026-10-22 → 2026-10-27 | Role-scoped Indonesian Text-to-SQL, AST and database read-only controls, 50/50 offline and 10/10 deployed-demo cases; two documented gaps | [Live](https://tanyadata.vercel.app/) · [Repo](https://github.com/Shiverion/techtest) · [Case study](https://shiverion.com/projects/southcity-ai-data-query-assistant) |
| **Universal Commerce Protocol Agent** | **3 · Substantial** | 2026-01-15 → 2026-01-15 | Federated discovery, live inventory checks, and conversational checkout across three backends | [Repo](https://github.com/Shiverion/ucp-agent) |
| **ProcureMind** | **2 · Focused** | 2026-01-20 → 2026-01-30 | Multi-stage RFQ parsing, product search, quote comparison, and response drafting | [Repo](https://github.com/Shiverion/ProcureMind) · [Live](https://procuremind.streamlit.app/) |
| **Cybersecurity Analyzer Agent** | **2 · Focused** | 2025-11-26 → 2025-12-03 | Semgrep-backed Python analysis with an agent explanation layer. It was deployed on Azure Container Apps and Google Cloud Run and is no longer hosted; the code is public. | [Repo](https://github.com/Shiverion/cybersecurity-agent) · [Case study](https://shiverion.com/projects/cybersecurity-analyzer) |
| **Trader Agent Simulator** | **1 · Exploratory** | — | Trade/rebalance agent loop, researcher agent, async multi-server handling, and multi-provider support | [Case study](https://shiverion.com/projects/trader-agent-simulator) · source private |
| **Indonesian Parliament Activity Chatbot** | **1 · Exploratory** | — | SQL-grounded natural-language access to member activity and agenda data | [Case study](https://shiverion.com/projects/parliament-chatbot) · source private |

### Production AI products

| Project | Level | Public timeline | Evidence of depth | Access |
| --- | --- | ---: | --- | --- |
| **ITN Ops Dashboard** | **4 · Extensive** | 2026-10-03 → 2026-10-06 | Company-internal EPC operations dashboard spanning eight areas, with viewer-scoped Google access, audited edits, and human-reviewed AI. The public stakeholder demo uses a fictional company with a Kimi-powered advisor (demo login). | [Repo](https://github.com/Shiverion/itn-ops-dashboard) · [Live demo](https://itnops.shiverion.com) · [Case study](https://shiverion.com/projects/itn-ops-dashboard) · production records and knowledge pipeline private |
| **InterviewMate AI** | **3 · Substantial** | 2026-02-28 → 2026-09-21 | Production-hosted recruiter prototype: batch CV screening (up to 50), scoped invitations, WebRTC voice + text interviews, and cited 0–4 evidence assessments for human review; latest branch adds centralized provider resolution (1,140 tests / 27 suites) | [Repo](https://github.com/Shiverion/interviewmate-ai) · [Live](https://interviewmate-ai.shiverion.com/) |
| **Case Vault** | **3 · Substantial** | — | Procedural case state, evidence consistency, suspect interrogation, and episodic progression | [Live](https://casevault.shiverion.com/) · [Case study](https://shiverion.com/projects/case-vault) · source private |
| **Financial Wellness Agent** | **3 · Substantial** | — | Public case study documents a six-agent workflow, receipts, budgets, goals, market data, queues, and cost controls. It ran on Google Cloud Run and is no longer hosted. | [Case study](https://shiverion.com/projects/financial-wellness-agent) · source private |
| **Distill / Paprika** | **2 · Focused** | — | Seven structured outputs, native paper input, interactive study modes, auth, persistence, and quotas | [Live](https://distill.shiverion.com) · [Case study](https://shiverion.com/projects/paprika) · source private |
| **PRD Generator** | **2 · Focused** | — | Structured generation, Markdown editing, BYOK handling, and client-side AST-to-PDF export | [Live](https://prdgenerator.shiverion.com/) · [Case study](https://shiverion.com/projects/prd-generator) · source private |
| **Meeting Summarizer** | **1 · Exploratory** | 2025-12-07 → 2025-12-07 | Transcription-to-summary pipeline with auth, PDF output, Cloud Run, Docker, and CI/CD. It is no longer hosted; the code is public. | [Repo](https://github.com/Shiverion/meeting-summarizer) · [Case study](https://shiverion.com/projects/meeting-summarizer) |
| **Career Digital Twin** | **1 · Exploratory** | 2025-08-05 → 2025-08-07 | Resume-grounded RAG assistant deployed as an interactive professional profile | [Repo](https://github.com/Shiverion/Resume-chatbot-with-RAG) · [Live](https://huggingface.co/spaces/Shiverion/career_conversations) |

### Human-centered software

| Project | Level | Public timeline | Evidence of depth | Access |
| --- | --- | ---: | --- | --- |
| **FocusForge** | **3 · Substantial** | 2025-12-22 → 2026-02-09 | Tauri desktop app combining distraction signals, Socratic review, achievements, analytics, and local state | [Repo](https://github.com/Shiverion/focusforge) · [Live](https://focusforge.shiverion.com/) · [Case study](https://shiverion.com/projects/focusforge) |
| **CourtIQ: On-Device Tennis Swing Coach** | **3 · Substantial** | — | On-device pose measurement, per-swing review, progress, and optional number-checked coaching; MVP advice covers forehands, hosted ball model unavailable | [Live](https://courtiq.shiverion.com/) · [Case study](https://shiverion.com/projects/courtiq) · source private |
| **Gymboard: From Muscle Map to Measurable Progress** | **2 · Focused** | — | Offline-first workout PWA connects anatomy, technique guidance, session logging, PRs, and progress analytics; local-first IndexedDB with optional Firebase sync | [Live](https://gym.shiverion.com/) · [Public overview](https://github.com/Shiverion/gymboard) · [Case study](https://shiverion.com/projects/gymboard) · application source private |
| **The Years We Lived: Interactive Memory Books** | **2 · Focused** | — | Tactile digital yearbooks with a full-screen reader, curated photo and film chapters, and a dedicated book studio; portfolio uses a six-second portrait iPhone GIF for its thumbnail and includes four desktop screenshots | [Live](https://memories.shiverion.com/) · [Case study](https://shiverion.com/projects/the-years-we-lived) · source private |
| **Baseline Pro** | **2 · Focused** | — | Localized coaching and booking product with schedule heatmaps, vouchers, content, badges, and admin tools | [Live](https://baseline-pro.vercel.app) · [Case study](https://shiverion.com/projects/baseline-pro) · source private |
| **Badminton Court Reservation System** | **2 · Focused** | 2024-11-20 → 2024-11-20 | Complete Python workflow covering scheduling conflicts, operating-hour validation, payment states, roles, and feedback | [Repo](https://github.com/Shiverion/Badminton-Court-Reservation-System) |

<details>
<summary><strong>Foundations & explorations</strong> — coursework, early software, and focused prototypes</summary>

These projects remain part of the record. They appear after the deeper work because their public artifacts show a narrower scope, a common reference pattern, or less project-specific documentation—not because they are without value.

| Project | Level | Public timeline | What it demonstrates | Access |
| --- | --- | ---: | --- | --- |
| **IBM Applied Data Science Capstone** | **1 · Exploratory** | 2026-02-07 → 2026-02-07 | Guided end-to-end workflow: scraping, wrangling, SQL, mapping, dashboards, and classification | [Repo](https://github.com/Shiverion/IBM-Applied-Data-Science-Capstone) |
| **Waste Classification with Transfer Learning** | **1 · Exploratory** | 2026-03-17 → 2026-03-17 | IBM course project using VGG16 feature extraction and fine-tuning for recyclable/organic images | [Repo](https://github.com/Shiverion/IBM-Classify-Waste-Products-Using-Transfer-Learning) |
| **Love Notes AI** | **1 · Exploratory** | 2026-02-13 → 2026-02-13 | Gemini-powered personalized message and card generator with a small full-stack product surface | [Repo](https://github.com/Shiverion/love-notes-AI) · [Live](https://lovenotes.shiverion.com) |
| **Generative AI with RAG & LangChain** | **1 · Exploratory** | 2026-04-19 → 2026-04-19 | Single-file PDF QA prototype using watsonx Granite, Slate embeddings, Chroma, and LangChain; README pending | [Repo](https://github.com/Shiverion/Project-Generative-AI-Applications-with-RAG-and-LangChain) |
| **Analyst Agent with LangChain** | **1 · Exploratory** | 2025-08-06 → 2025-08-06 | Gradio CSV agent for questions, calculations, charts, and suggested insights | [Repo](https://github.com/Shiverion/Analyst-Agent-Langchain) |
| **Data Analysis with OpenAI Assistants** | **1 · Exploratory** | 2025-08-06 → 2025-08-06 | Alternate CSV-analysis prototype using Assistants API Code Interpreter | [Repo](https://github.com/Shiverion/Data-analysis-using-OpenAI-Assistant) |
| **Company Scraper** | **1 · Exploratory** | 2025-08-03 → 2025-08-03 | Website extraction and streamed brochure generation through GPT-4o or Gemini | [Repo](https://github.com/Shiverion/company-scrapper) |
| **AWS Portfolio Experiment** | **1 · Exploratory** | 2025-11-24 → 2025-11-27 | Infrastructure/deployment experiment; project-specific root documentation is still pending | [Repo](https://github.com/Shiverion/aws-portfolio) |

</details>

### Private and client context

| Work | Level | Public timeline | Context |
| --- | --- | ---: | --- |
| **PT Internasional Teknik Nusantara website and internal AI systems** | **Not scored** | — | Leads AI-enabled transformation through an internal-knowledge business dashboard, a unified ERP/project intelligence view, and human-reviewed AI workflows for finance reporting, tax processes, project analysis, consulting, and document work. ITN Ops MCP is a separate internal OAuth 2.1 connector with viewer-scoped reads and approval-gated writes; its source and production records are private. |

## Certifications

### Geospatial Information Technology (GIT) in Fragile Contexts

**United Nations Institute for Training and Research (UNITAR) / UNOSAT** · Certificate of completion · August 14, 2026

A United Nations geospatial training credential for the GIT in Fragile Contexts course. The source is a private personal certificate record; the portfolio provides a public preview and copy.

- [Portfolio certificate page](https://shiverion.com/certifications)
- [Certificate PDF](https://shiverion.com/certificates/unitar/geospatial-information-technology-fragile-contexts.pdf)
- No public repository applies; source private.

### NASA ARSET — Fundamentals of Remote Sensing

**NASA Applied Remote Sensing Training (ARSET) Program** · Certificate of completion · September 3, 2026

A NASA ARSET training credential covering the fundamentals of remote sensing. The source is a private personal certificate record; the portfolio provides a public preview and copy.

- [Portfolio certificate page](https://shiverion.com/certifications)
- [Certificate PDF](https://shiverion.com/certificates/nasa/fundamentals-of-remote-sensing.pdf)
- No public repository applies; source private.

### NASA Open Science 101 & NASA Open Science Essentials

**NASA Open Science (NASA Science Mission Directorate)** · Foundational-level badges · Issued August 17-18, 2026

Two-part open science training: Essentials gives a high-level overview, and 101 goes deeper into planning, conducting, and participating in open science research — legal/ethical considerations and best practices for open code, data, results, and tools.

- [Open Science 101 badge (Credly)](https://www.credly.com/badges/a189b7d3-4282-46e7-9e55-75e0dcb303ee/public_url)
- [Open Science Essentials badge (Credly)](https://www.credly.com/badges/a3b0471e-2e1e-45bf-847e-cdb2fdf12fb6/public_url)
- [Portfolio certificate page](https://shiverion.com/certifications)
- No public repository applies; badge issuer verification via Credly.
### AMD AI Academy — AI on AMD & AMD ROCm Certified Associate

**AMD AI Academy / AMD ROCm** · AI certificate and associate certification · September 13-17, 2026

Two AMD credentials covering AI on AMD and AI/HPC application development, optimization, and deployment on AMD Instinct GPU platforms using ROCm and HIP. The ROCm credential ID is 849f7145-dd55-4559-8f8e-bd0edf35234d; valid through September 17, 2028. The source is a private personal certificate record; the portfolio provides public copies and the badge asset.

- [AI on AMD certificate](https://shiverion.com/certificates/amd/ai-on-amd.pdf)
- [AMD ROCm certificate](https://shiverion.com/certificates/amd/amd-rocm-certified-associate.pdf)
- [AMD ROCm badge](https://shiverion.com/Badges/amd-rocm-certified-associate.png)
- [AMD ROCm certification details](https://developer.amd.com/rocm-certified/)
- [Portfolio certification and badge gallery](https://shiverion.com/certifications)
- No public repository applies; source private.
## Capabilities

| Area | Working range | Evidence in this index |
| --- | --- | --- |
| **Agents & tool systems** | MCP · OpenAI Agents SDK · LangGraph · CrewAI · n8n | Tool boundaries, orchestration, deterministic evals, multi-agent workflows |
| **Retrieval & LLM evaluation** | Gemini · OpenAI · Hugging Face · FAISS · BM25 · IndoBERT · QLoRA | Human review, execution tests, ablations, cost and failure analysis |
| **Product engineering** | Next.js · React · FastAPI · Firebase / Firestore · WebRTC · Tauri | Auth, quotas, persistence, real-time media, local and cloud delivery |
| **ML & data** | PyTorch · XGBoost · scikit-learn · Pandas · GeoPandas · NetworkX · Sentinel-1 SAR · Bioinformatics · Perturb-seq · Polars · DuckDB · SQL · AMD ROCm · HIP | Registered QC pipelines, evidence triage, chronological backtests, proper scores, calibration, conformal uncertainty, survival analysis, geospatial/network accessibility modeling, interpretability, resource benchmarks |
| **Delivery** | GCP · Cloud Run · Vercel · Docker · CI/CD | Public demos, container delivery, serverless products, automated checks |

## System Design

This repository is the public, machine-readable entry point to the portfolio. Its "system" is a content pipeline that keeps three views of the same facts consistent.

### Requirements

- **Readers**: recruiters skimming on GitHub, and AI tools (search assistants, coding agents) that fetch a single README.
- **Accuracy**: every metric links to the artefact that produced it (repo, paper, or case study).
- **Privacy**: private source repos are labelled as such and never linked as if public.
- **Freshness**: updated whenever a project is added, removed, or materially changed.

### How the Content Flows

```mermaid
flowchart TD
    subgraph sources["Evidence sources"]
        repos["Project and showcase repos<br/>README, evidence, evals"]
    end

    subgraph content["Portfolio content"]
        data["portfolioData<br/>Shiverion.github.io/src/App.jsx"]
    end

    subgraph views["Synchronized views"]
        site["shiverion.com pages<br/>sitemap and llms files"]
        prompt["Career-Twin system prompt<br/>same commit"]
        readme["This README<br/>same change set"]
    end

    subgraph audiences["Published outcomes"]
        answers["Career-Twin agent answers"]
        readers["GitHub readers<br/>and AI tools"]
    end

    repos -->|"summary, metrics, links"| data
    data -->|"build"| site
    data --> prompt
    data --> readme
    prompt --> answers
    readme --> readers
```

### Design Choices

| Decision | Benefit | Cost |
| --- | --- | --- |
| A single README rather than a site or JSON API | Zero hosting; renders on GitHub; trivially fetchable by AI tools | Manual sync with the portfolio |
| Depth tiers ("How this index is curated") | Readers can tell research-grade work from coursework | Requires judgement on every update |
| Measured-outcome table at the top | Claims are scannable and each one is sourced | Must be re-verified when a project changes |
| SVG banner assets with a mobile variant | Consistent branding without external images | Two assets to maintain |

### What to Revisit as It Grows

- Generate this README from the same structured data as `portfolioData`, so the three views cannot drift.
- Add a CI link checker so dead demo and repo links fail fast.
- Publish a companion `projects.json` for tools that prefer structured data.

## Connect

The fastest way to understand my work is to inspect the repository, read the benchmark, or try the product:

- **Portfolio:** [shiverion.com](https://shiverion.com/)
- **GitHub:** [github.com/Shiverion](https://github.com/Shiverion)
- **LinkedIn:** [linkedin.com/in/izzulhaq-iqbal](https://www.linkedin.com/in/izzulhaq-iqbal/)
- **Writing:** [medium.com/@miqbal.izzulhaq](https://medium.com/@miqbal.izzulhaq)
- **ORCID:** [0009-0009-6482-1899](https://orcid.org/0009-0009-6482-1899)
- **Credly:** [credly.com/users/shiverion](https://www.credly.com/users/shiverion)

This repository is a maintained index of public repositories, live products, selected private work, and the evidence currently available for each.

---

<p align="center">
  <sub>“Mystery gives life meaning. Agency gives life motion.”</sub><br>
  <samp>BUILD // MEASURE // LEARN</samp>
</p>
