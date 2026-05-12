# Candidate Workflows

---

# GenoMAS
## Material
- Paper link: https://arxiv.org/abs/2507.21035
- Code link: https://github.com/Liu-Hy/GenoMAS

## Overview. Summarize this workflow in a few sentences.
GenoMAS is a multi-agent LLM framework for end-to-end automated **gene expression analysis** — specifically gene-trait association (GTA) studies on transcriptomic data from the Gene Expression Omnibus (GEO) and The Cancer Genome Atlas (TCGA). Six specialized LLM agents (PI, GEO Data Engineer, TCGA Data Engineer, Statistician, Code Reviewer, Domain Expert) collaborate via typed message passing to identify cohorts, preprocess heterogeneous data, and run regularized regression (Lasso/ComBat) to find genes significantly associated with phenotypic traits while controlling confounders (§4.2). Agents do not just plan — they generate, review, debug, and revise executable Python code organized as "Action Units" forming a dynamic DAG (§4.3.1, Fig. 2). Evaluated on the GenoTEX benchmark (1,384 GTA tasks across 132 traits, 913 datasets), GenoMAS achieves 60.48% F1 vs GenoAgent's 51.52% — about a 9 pp absolute F1 gain — at $307.26 vs $341.58 in API cost (≈10% reduction; Table 1).

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong candidate** under the updated criterion 3. Satisfied: (1) **Agentic** — strong multi-agent design with heterogeneous LLM backbones (Claude Sonnet 4 for coding, OpenAI o3 for planning/review, Gemini 2.5 Pro for domain expertise, plus DeepSeek R1 and Qwen3 235B as open-source alternatives via Novita); (2) **Mixed bottleneck profile** — cohort-download IO (~42 GB benchmark) contrasts with the LLM-call-dominated Action-Unit stages; (3) **Inference-intensive** — under pattern (b), thousands of LLM calls per session and hundreds of millions of tokens across the 1,384-task GenoTEX benchmark with $307.26 API cost are the workflow's dominant cost (see Inference section); pattern (a) trained-model batched inference is *not* present, but criterion 3 is now satisfied via (b); (4) **Compute-intensive** — Lasso/ComBat/GSEA over ~20,000 genes × <1,000 samples per cohort; (5) **Distinct dynamic DAG** — guided planning with retraction/backtracking. The defining nuance: GenoMAS is the candidate where pattern-(b) inference (LLM API cost) is the dominant inference axis — a clean test for hybrid HPC+cloud LLM scheduling.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes, six agents in three categories (§4.2):
- **PI agent (orchestrator)** — task decomposition, dependency-aware scheduling, parallelizes preprocessing across cohorts (planning pattern).
- **Data Engineer agents (GEO + TCGA)** — programming agents that generate/revise preprocessing code via Action Units (tool-use + iterative refinement + code memory reuse, ~65% reuse rate, §5.4).
- **Statistician agent** — programming agent for regression analysis with confounder adjustment.
- **Code Reviewer** — reflection/critique agent validating code in isolated context (review-revision loop, ~351 review requests/session, Fig. 5).
- **Domain Expert** — biomedical RAG-style consultant providing gene synonym mapping (NCBI Gene), Open Targets prioritization, and clinical feature extraction (knowledge-grounded reasoning).

Coordination uses a typed message bus (CODE_WRITING_REQUEST, CODE_REVIEW_RESPONSE, etc.) with topological constraints (§4.2 Message-Driven Task Progression).

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes, moderately. Data-engineering stages download and parse GEO/TCGA cohorts (raw microarray probes, RNA-seq counts, semi-structured clinical metadata) — 913 datasets, ~42 GB benchmark download. Per-cohort preprocessing involves streaming pipelines and selective column loading to avoid OOM (§4.4). Stage is **IO-bound by data retrieval and parsing**, not by model inference. Scale is meaningful but not extreme by HPC standards (sub-TB).

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
**Yes — under pattern (b) (high-volume LLM/agent calls), this is GenoMAS's dominant cost. Pattern (a) is absent.**

- **Pattern (b) — high-volume LLM/agent calls (dominant):**
  - **Per-problem token volume**: ~163K input + 7K output tokens (Table 1) — i.e., ~170K tokens per problem and ~3.4M tokens per 20-problem session.
  - **Campaign cost**: $307.26 in API spend across the 1,384-task GenoTEX benchmark (Table 1) — on the order of hundreds of millions of cumulative LLM tokens.
  - **Heterogeneous LLM stack** (§5.1): Claude Sonnet 4 for coding, OpenAI o3 for planning/review, Gemini 2.5 Pro for domain expertise, plus DeepSeek R1 and Qwen3 235B served through Novita as open-source alternatives.
  - **Per-problem LLM-call estimate** (derived from source code, not directly reported): only the *request-arrival* side of message handling triggers `ask_llm()`; *response-arrival* and most state transitions are procedural. Cross-checking Fig. 5b request volumes (~634 Code-Writing, ~634 Planning, ~351 Code-Review, ~250 Code-Decision per 20-problem session) and applying the ~65% Code-Writing cache hit rate (§5.4): the workflow makes **~1,500 LLM calls per 20-problem session ≈ ~75 LLM calls per problem ≈ ~104K LLM calls across the full GenoTEX benchmark** — averaging ~2,300 tokens per call.
  - **Cumulative LLM call cost is the dominant cost of every Action Unit** — the paper's own framing. Cleanly inference-intensive under pattern (b).
  - **Note on the message-vs-call distinction**: per-session messaging is ~3,438 messages (Fig. 5a, ~172/problem), but messages and LLM calls are *not* 1:1. Many messages (PLANNING_RESPONSE parsing, CODE_WRITING_RESPONSE execution, CODE_REVIEW_RESPONSE routing, PI `TASK_REQUEST` dispatch, TIMEOUT) are produced procedurally without any model call. Use the ~75 LLM-calls/problem estimate, not the message count, when reasoning about inference throughput.
- **Pattern (a) — trained-model batched inference: not present.** GenoMAS does *not* invoke a specialized trained predictor (CNN / foundation model / MLIP) on batched data. The code it generates runs Lasso/ComBat/GSEA — classical statistics, not deep-model property prediction over many graphs/sequences.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes, modestly. The Statistician's generated code runs Lasso logistic regression with ComBat batch-effect correction, population-stratification adjustment, missing-value imputation, AUROC/F1 evaluation, and GSEA enrichment scoring across ~20K genes (§3.4). The paper reports ~0.3 GB CPU RAM per problem during execution (§5.1), so this is not a separate dominant bottleneck — it is overshadowed by LLM API latency/cost.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**Highly dynamic.** The workflow is decomposed into Action Units forming a runtime DAG (§4.3.1) where the agent at each step *chooses* among: advance to next unit, revise current unit, skip optional steps, **retract** to an earlier state and re-execute (Fig. 2), or terminate. The PI agent dynamically schedules cohort preprocessing in parallel based on cohort independence. Overall pattern = **hierarchical orchestration + per-agent iterative refinement loop with backtracking**. Branching depends on intermediate execution success, code-review verdicts, and discovered data characteristics — making it a true dynamic DAG, not a static pipeline.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Weak — contingent on refactor.** Single asyncio process: `main.py:15-174` is the only entrypoint, building an `Environment` (`environment.py:17`) holding all 6 agents and calling `await env.run(...)`. `Environment.run` (`environment.py:221-387`) drives all stages — for every `(trait, condition)` it sequentially calls `run_task(Role.GEO_AGENT)`, `run_task(Role.TCGA_AGENT)`, then `run_task(Role.STATISTICIAN_AGENT)`. Agents communicate via in-memory `self.message_queue` routed by `core/messaging.py`. No CLI per agent, no Snakefile, no SLURM/PBS examples, no Dockerfile — only `.sh` is `ollama.sh`. Per-cohort isolation (`run_task_isolated`, `_preprocess_single_cohort` at lines 152-219) is the favorable refactor seam. Estimated **~1–2 weeks of moderate refactor** to externalize stages: a few hundred LOC of orchestration shim plus a stage-state schema for serializing PI/CodeReviewer/DomainExpert message state across SLURM job boundaries. See `orchestration_readiness_audit_1.md` §4.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Compared to **SRAgent** (whose distinct contribution is high-volume **data-curation IO** — agentic ingestion of SRA single-cell datasets) and **SciLink** (whose distinct contribution is **theory-in-the-loop simulations** mixing LLM agents with materials physics solvers), GenoMAS contributes a different pattern: **dynamic code-generating DAG with retraction/backtracking**, where the workflow shape is determined by Action Unit selection and per-step code-review outcomes. The optimization opportunity is *cross-cohort embarrassingly parallel preprocessing fan-out* combined with *speculative/back-trackable execution*, plus *code-snippet memory reuse* (~65% reuse rate, 57.8 min saved over 50 cohorts, Fig. 4) — none of which the other two emphasize.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
The reference runs used 6 RunPod cloud GPU instances (16 vCPU, 94 GB RAM each, §5.1). LLM calls go to proprietary APIs (Claude/OpenAI/Gemini) and Novita-hosted open models — **internet access is mandatory**. Generated analysis code is CPU-only (~0.3 GB RAM/problem) and runs Python/scikit-learn/pandas — easily HPC-friendly. **No Docker** in the repo; dependencies via `requirements.txt`. Best deployment = **hybrid**: keep LLM calls in cloud (or via PNNL-hosted endpoints for open models), run the heavy parallel cohort processing on Deception's CPU nodes. Pure-HPC feasible only if open-source backbones (DeepSeek R1, Qwen3 235B) are self-hosted on Deception GPUs.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
1. **LLM-call latency dominates** — async LLM calls are already used (§4.4); a dynamic scheduler could co-locate review and writing requests, exploit multi-tenant batching across cohorts, and route cheaper models for low-stakes Action Units.
2. **Embarrassingly parallel cohort fan-out** — the PI agent's per-cohort independence is a textbook fan-out/fan-in suitable for HPC array jobs, currently bounded by `max_workers` CLI flag.
3. **Code-memory reuse cache** is a workflow-level optimization a dynamic system could elevate to a shared, persistent cross-run store (especially valuable on Deception with persistent scratch).
4. **Backtracking / retraction** wastes prior compute — checkpointing intermediate Action Unit state and replaying selectively (rather than full retraction) is a clear dynamic-workflow gain.
5. **Data locality** — staging GEO/TCGA cohorts to HPC scratch once and reusing across the 1,384 GTA tasks (vs. re-downloading) would convert this to a fully on-prem job.
6. **Hybrid placement policy** — keep API-bound reasoning in cloud, push CPU-heavy regression and IO-heavy cohort preprocessing to Deception, with a workflow scheduler arbitrating data movement.

---

# SRAgent
## Material
- Paper link: https://www.biorxiv.org/content/10.1101/2025.02.27.640494 (DOI: 10.1101/2025.02.27.640494)
- Code link: https://github.com/ArcInstitute/SRAgent

## Overview. Summarize this workflow in a few sentences.
SRAgent / scBaseCount is a continuously running, AI-agent-curated pipeline that mines all publicly accessible 10x Genomics single-cell RNA-seq datasets from NCBI's Sequence Read Archive (SRA), curates their metadata, and uniformly reprocesses raw reads into harmonized count matrices. The system has two coupled components: (1) `SRAgent`, a hierarchical LangGraph multi-agent layer that discovers SRX accessions, extracts metadata (tissue, disease, chemistry, species, suspension type), and writes results to a PostgreSQL DB; and (2) `scRecounter`, a Nextflow pipeline that downloads FASTQs via `fastq-dump`/`fasterq-dump`, auto-detects 10x chemistry, and aligns reads with STARsolo to produce 15 count-matrix variants per SRX. To date it has processed 208,939 SRA experiments, reprocessed 61,381, mapped 13.8 × 10¹² reads, and assembled >502M cells across 27 organisms and 75 tissues (Fig. 1A, Sec. 2.1). Cell-type annotation uses the STATE foundation model (ESM2-based, ~100M–600M params) plus a Tabula Sapiens-trained classifier.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong candidate.** All required criteria are clearly satisfied:
- Agentic: hierarchical supervisor-worker LangGraph multi-agent system (satisfied).
- Mixed bottleneck profile: heavy IO (SRA FASTQ download), heavy compute (STARsolo alignment), batched trained-model inference (STATE embeddings on 502M cells), and LLM agent reasoning (satisfied).
- Inference-bound stage: STATE Embedding model invoked across 166M+ human cells with batch size 3072 on 4 GPUs (satisfied).
- Compute-intensive: STARsolo alignment of trillions of reads, STATE training (satisfied).
- Distinct dynamic DAG: per-SRX fan-out with conditional gating from agentic discovery (satisfied).

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — a hierarchical multi-agent system built on LangGraph (Methods 5.1, Fig. 2A,D). The architecture uses a **supervisor-worker pattern with ReAct sub-agents** rather than a single ReAct agent (the authors explicitly say a single ReAct agent was insufficient). Agents include: `find-datasets` agent (planning), `entrez` agent (tool-use over eSearch/eFetch/eSummary/eLink), `ncbi-fetch` agent (BioProject/BioSample/GEO scraping), `bigquery` agent (SRA BigQuery), `sragent` agent (orchestrator), and a `tissue-ontology` agent that performs **RAG over a ChromaDB vector store** of Uberon terms with OLS validation. Patterns covered: planning (supervisor), tool-use (Entrez sub-agents), RAG (ontology lookup), and multi-agent coordination (hierarchical delegation).

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes — this is the primary bottleneck. SRA FASTQ download per SRX is large (typically multi-GB to tens of GB per experiment), and the corpus spans 208,939 candidate SRX accessions and 13.8 × 10¹² mapped reads (Sec. 2.3). Output count matrices are stored in `gs://arc-ctc-scBaseCount/2025-02-25` on Google Cloud Storage. The tasks are IO-bound from: (a) `fastq-dump`/`fasterq-dump` SRA pulls over the internet, (b) NCBI Entrez API calls (rate-limited at 3–10/s), (c) ChromaDB vector retrieval, and (d) writing h5ad outputs to GCS. NCBI rate limits dominate the agent stage (jobs triggered every 1–5 min, peak 300 datasets/hour, Methods 5.1).

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
Yes — both patterns are present, dominant on different axes.

- **Pattern (a) — trained-model batched inference** (wall-clock-dominant during global re-embedding): the STATE Embedding model (108M–600M params, ESM2-based transformer, Methods 5.9, 5.11) is invoked on **every cell in scBaseCount**: 166,381,968 human cells annotated, 214M cells used in training, batch size 96 with grad accumulation 8 (effective batch 3072) on 4 GPUs. Per-tissue logistic regression classifiers are then run across all cells. This is millions to hundreds-of-millions of batched forward passes per refresh.
- **Pattern (b) — high-volume LLM/agent calls** (dollars-dominant during continuous curation): SRAgent's metadata curation costs **$17,000 in cumulative LLM spend** with **13.2 × 10¹² tokens** across 208,939 SRX accessions (Sec. 2.2 — authors' own estimate, not a measured count). Per-dataset average is ~63M tokens / ~$0.08, with mean 80s wall-clock. The system is a 3-level hierarchy of LangGraph `create_react_agent` ReAct loops (supervisor `sragent` → middle agents `entrez`/`ncbi_fetch`/`bigquery`/`sequences` → leaf agents `esearch`/`esummary`/`efetch`/`elink`), so a single dataset triggers dozens-to-hundreds of LLM calls distributed across the nested loops. The paper does not report LLM-call counts directly (LangSmith traces would, but were not published); use the token volume and dollar cost as the load-bearing claims.

In summary: pattern (a) dominates GPU wall-clock during re-embedding refresh; pattern (b) dominates dollar cost during the always-on agent curation loop. Both qualify SRAgent under criterion 3.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes, two distinct compute stages on top of inference:
- **STARsolo alignment** in `scRecounter` (Methods 5.5): maps reads from each SRX with 4 standard feature-annotation strategies (Gene, GeneFull, GeneFull_Ex50pAS, GeneFull_ExonOverIntron) × 3 multi-mapping strategies (Unique, Uniform, EM) = 12 matrices, plus Velocyto's 3 sub-matrices (Spliced, Unspliced, Ambiguous) — totaling 15 matrices/SRX. Aligning 13.8 × 10¹² reads is the largest single compute cost, separate from data movement.
- **STATE foundation model training** at 100,000 optimization steps on 4 GPUs (Methods 5.9), plus PCA / silhouette / DEG ranking on 250K–500K cell subsets per tissue.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**Dynamic, two-tier hierarchical fan-out/fan-in with periodic refresh.** The top tier is a long-running cron-like loop that polls SRA for new accessions; each newly discovered accession dynamically spawns a sub-DAG of agent tool calls whose shape depends on intermediate metadata (e.g., whether SRX is 10x, whether tissue maps to a single Uberon term, whether disease label is needed). Validated SRXs fan out into the `scRecounter` Nextflow DAG (chemistry detection → reference selection → full download → STARsolo → matrix write) where the STAR parameter branch is itself data-dependent. Outputs fan-in to PostgreSQL + GCS, then to a global STATE embedding/annotation pass. This is **dynamic** — both the set of stages spawned per SRX and the cadence of refreshes are determined at runtime.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Strong** (note: **skipped per PI directive** — colleague is on it; orchestrability is documented for completeness). Modular Nextflow + Snakemake pipeline (`scRecounter`) shipped, with explicit chemistry-detection → reference-selection → full-download → STARsolo → matrix-write stages. Nextflow already supports SLURM executors — adapting from the current GCP-Batch path to a SLURM environment is a configuration change, not a refactor. SRAgent layer itself runs on Cloud Run + GCP Batch but the agentic logic is exposed via Python CLIs (`SRAgent/cli/*`). PostgreSQL state + GCS staging give clean external checkpoints.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
SRAgent contributes the **"continuously refreshing data-curation crawler with massive batched inference over a growing corpus"** pattern. Versus **GenoMAS** (agents writing analysis code on a fixed cohort, compute-light) and **SciLink** (agents driving theory-in-the-loop simulations, simulation-heavy), SRAgent is uniquely characterized by (a) external rate-limited IO (NCBI/SRA) gating fan-out, (b) per-shard alignment that is embarrassingly parallel but bandwidth-limited, and (c) periodic global re-embedding of hundreds of millions of cells with a trained foundation model. It is the only candidate whose dominant cost mixes WAN data transfer with thousands-to-millions of batched trained-model calls in the same workflow run.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
Currently **GCP-native**: SRAgent runs on Cloud Run (2 CPU / 2 GB / job, Methods 5.1), scRecounter runs on Cloud Run + GCP Batch with a 3-dataset cap per run (Methods 5.2), PostgreSQL on Cloud SQL, outputs on GCS, ChromaDB for ontology RAG, container images via Google Artifact Registry. Hard dependencies: internet access to NCBI Entrez/SRA, OpenAI/Anthropic API keys, GPU for STATE training/embedding (4 GPUs used), Docker, Nextflow, Conda/Mamba. **Hybrid HPC + cloud is a natural fit for Deception**: agent layer + ontology RAG + NCBI download stay on cloud (egress + API rate limits), while STARsolo alignment and STATE inference/training move to Deception GPUs/CPUs, with GCS as the staging layer. No fundamental HPC blockers — Nextflow already supports SLURM executors — but the current code path assumes GCP Batch.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
- **Data movement is the headline bottleneck**: SRA download dominates wall-clock per SRX. Opportunities: predictive prefetch using the agent's metadata classification, locality-aware scheduling that co-locates STARsolo with cached FASTQs, and tiered staging (GCS → Deception scratch).
- **NCBI rate-limit gating**: the current 3–5 datasets per 1–5 min cron cap is artificial and could be replaced by a token-bucket scheduler that adaptively shifts agent work to cloud while compute runs on HPC.
- **Inference throughput**: STATE re-embedding of 500M+ cells is a prime target for batched-inference scheduling (vLLM/Triton-style batching, GPU pooling on Deception, dynamic batch-size tuning).
- **Agent-coordination cost**: $17K and 13.2T tokens for metadata curation suggests heavy savings from prompt caching, sub-agent result memoization, and routing easy SRX cases to small models.
- **Dynamic DAG re-planning**: when STARsolo fails or barcode validity <30%, the workflow currently drops the SRX — a dynamic-workflow system could re-route to alternative chemistries or trigger an agent debugging loop instead.

---

# SciLink
## Material
- Paper link: https://arxiv.org/abs/2508.06569
- Code link: https://github.com/ziatdinovmax/SciLink

## Overview. Summarize this workflow in a few sentences.
SciLink is an open-source multi-agent AI framework (Yao et al., PNNL/ORNL/AtomQ, Aug 2025) for materials characterization that "operationalizes serendipity" by automatically converting raw experimental observations (microscopy images, hyperspectral datacubes, 1D spectra) into structured falsifiable scientific claims, scoring those claims for novelty against the published literature, and triggering theory-in-the-loop simulations (currently DFT via VASP) for any flagged-novel finding (Sec. 2.1, Fig. 1b). It uses a hybrid AI strategy: specialized ML/CV models do quantitative data analysis while LLMs (Gemini 2.5 by default, with local Gemma 3 27B QAT as an alternative) orchestrate, reason, and write executable code (Fig. 2, Sec. 2.5).

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong candidate.** Satisfied: (1) agentic — multi-agent across three categories: experimental analysis, literature, simulation; (2) data-intensive — microscopy/hyperspectral ingestion plus literature retrieval/RAG; (3) inference-bound — trained CV models (CNN, SAM, GMM) applied per-pixel/per-patch on atomic-resolution images and per-spectrum on hyperspectral cubes; (4) compute-intensive — VASP DFT is the explicit theory-in-the-loop stage; (5) distinct dynamic DAG — claim-conditional fan-out into novelty assessment plus iterative self-correcting structure validation. Unknown: exact batch sizes per inference call and per-run DFT job counts (paper does not quantify either).

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes, multiple. Experimental analysis agents (GeneralMicroscopy, AtomisticMicroscopy, MesoscaleMicroscopy, Hyperspectral, CurveFitting) follow a tool-use pattern: an LLM picks the right toolbox (FFT/NMF, CNN+GMM, SAM, spectral unmixing) and parametrizes it (Sec. 2.1). Literature agents wrap FutureHouse's Crow and Owl as a RAG-over-published-literature pair feeding a NoveltyScorer LLM that grades 1–5 against a rubric (Sec. 2.2). Simulation agents (TheoryRecommender, StructureGenerator, multi-modal StructureValidator, ComputationalSetup) form a reflection/self-correction loop: StructureGenerator emits ASE Python scripts, an executor sandbox runs them, StructureValidator critiques code + coordinates + 3D renders, and feedback iterates until valid (Sec. 2.3, Fig. 3b). An LLM Orchestrator plans which agents to invoke. The repo also exposes Planning, BO, and MCP-server agents.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes. (1) Ingestion of HAADF-STEM/AFM/TEM images (megapixel-scale atomic-resolution frames) and hyperspectral datacubes such as TEPL/EELS-SI/EDS (3D arrays — 2D spatial × spectral, easily 100s of MB to GBs per scan). (2) Literature retrieval through FutureHouse Crow/Owl is a RAG/IO-bound stage querying remote indices over external APIs for every generated claim. (3) DFT staging produces POSCAR/INCAR/KPOINTS that must be staged to HPC scratch and trajectories pulled back. These stages are dominated by network/storage IO rather than FLOPs.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
Yes — primarily under pattern (a), with pattern (b) as a meaningful secondary contributor.

- **Pattern (a) — trained-model batched inference (dominant)**: the AtomisticAnalysisAgent runs an ensemble of deep CNNs plus a Gaussian mixture model over every atomic column in HAADF-STEM images to classify local environments (Fig. 4, Example 1: thousands of detected columns × ensemble members per image). The MicroscopyAnalysisAgent uses Meta's SAM for segmentation (transformer inference per patch). HyperspectralAnalysisAgent runs spectral unmixing/NMF iteratively across all pixels of a datacube. These are batched trained-model inferences (thousands of forward passes per run) and dominate that stage's cost.
- **Pattern (b) — LLM/agent calls (secondary, non-trivial)**: the StructureGenerator → executor → StructureValidator self-correction loop iterates LLM calls until the generated atomistic structure is valid (Sec. 2.3, Fig. 3b). Per-claim novelty scoring and FutureHouse Crow/Owl literature retrieval also drive LLM calls per claim. The paper does not quantify total LLM call count or cost, but the iterative validation loop and per-claim fan-out put this in the "many LLM calls per run" range — not yet at SRAgent's $17K or GenoMAS's hundreds-of-millions-of-tokens scale, but materially above one-off.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes. The Physical Simulations workflow culminates in VASP DFT runs on disordered, defect-containing supercells across three worked examples: a MoS₂ monolayer with disulfur vacancies (Example 1, Fig. 4); a graphene-oxide (rGO) sheet under human-in-the-loop guidance (Example 2, Fig. 5); and the PTCDI organic semiconductor analyzed via hyperspectral TEPL (Example 3, Fig. 6). Specific supercell dimensions are not stated in the paper text. DFT on these supercells is hours-to-days of MPI/GPU HPC compute. Sec. 2.6 explicitly calls out the "time discrepancy" between seconds-scale experimental sensing and DFT's hours-to-days, and proposes ML interatomic potentials (MACE, Allegro, DeePMD, refs. 29–37) as a future accelerator — itself another batched trained-model inference workload.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
Dynamic and conditional. Stage 1 (analysis) is data-type-routed by the Orchestrator. Stage 2 (claim generation) fans out: every claim spawns an independent literature query + novelty-scoring branch (parallel fan-out, fan-in to a novelty report). A conditional gate ("Novel Claims?", Fig. 1b) decides whether to launch the simulation sub-DAG, which is itself an iterative refinement loop (Generate → Execute → Validate → feedback) followed by ComputationalSetup that fans out one DFT job per recommended structure. Optional human-in-the-loop edges re-enter the analysis stage (Example 2, Fig. 5). Net pattern: linear ingestion → claim-fanout → conditional iterative-refinement subgraph → HPC fan-out.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Strong — best orchestration interface of the scientific-content candidates.** Real CLI per stage: `scilink plan|analyze|simulate|prepare_ff|serve|ui` in `scilink/cli/`. DFT dispatch is genuine: file-generation via `VaspInputAgent.generate_vasp_inputs()` (`scilink/agents/sim_agents/vasp_agent.py:213`) or rule-based `Atomate2Input.generate()` (`scilink/agents/sim_agents/atomate2_utils.py:22`), submission via `submit_vasp_job()` (`scilink/agents/sim_agents/simulation_orchestrator_tools.py:1201-1304`) and a clean scheduler abstraction at `scilink/hpc/scheduler.py` (504 lines, SLURM/PBS/LSF with `SlurmScheduler.submit()` running `sbatch` at line 148). Auto-detection via `command -v squeue/qsub/bsub` in `scilink/hpc/probe.py`. Ships Dockerfiles (`Dockerfile`, `Dockerfile.scilink_mdanalysis`) and `examples/vasp/benchmark_suite.py` which emits per-case SLURM scripts plus `submit_all.sh`. Trade-off: no `scilink run pipeline.yaml` single workflow CLI — our dynamic-DAG harness has to drive the per-stage calls itself. See `orchestration_readiness_audit_1.md` §2.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Versus GenoMAS (LLM-agents-write-code over tabular gene-expression) and SRAgent (cloud-curation of bioinformatics data), SciLink uniquely combines (a) batched trained-CV-model inference on scientific images and (b) HPC first-principles simulation gated by an LLM-judged novelty score. Its distinctive dynamic-DAG pattern is **conditional simulation fan-out**: the number and type of HPC jobs are unknown until LLM-driven novelty scoring completes mid-run. This makes it the prime exemplar in the set for hybrid HPC+cloud scheduling where cloud LLM/RAG calls dynamically gate burst HPC submissions.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
The repo ships Dockerfiles (`Dockerfile`, `Dockerfile.scilink_mdanalysis`) and `pyproject.toml`, with `pip install scilink[sim]` pulling ASE/atomate2. Cloud dependencies: Google Gemini (default), optionally OpenAI/Anthropic, and FutureHouse Crow/Owl APIs — all require outbound internet. CV models (CNN ensembles, SAM) and the local Gemma 3 27B QAT path want a GPU (paper specifies an RTX A6000 48GB for local LLM). VASP DFT requires HPC with licensed binaries and an MPI scheduler. Hybrid deployment fits naturally: analysis + LLM orchestration on cloud or on a GPU login node, DFT staged out to PNNL Deception via SLURM. Pure-HPC deployment is feasible only if internet egress to FutureHouse and Gemini is allowed (or fully replaced by local Gemma + a local literature index).

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
1. **Experiment-vs-DFT timescale gap** (Sec. 2.6, seconds vs hours-days) — the obvious lever is replacing/pre-screening DFT with batched MLIP inference (MACE/Allegro/DeePMD), turning the HPC stage itself into another GPU inference workload schedulable on either tier.
2. **Per-claim literature fan-out** is a serial-by-default IO stage that should be parallelized and cached across runs.
3. **StructureGenerator/Validator self-correction loop** is latency-dominated by sequential LLM round-trips and is a candidate for speculative parallel candidate generation.
4. **Batched CV inference on multi-GB hyperspectral cubes** benefits from data-locality-aware placement (run inference where the instrument writes data, not after a cloud round-trip).
5. **Conditional novelty gate** is an ideal point for a dynamic scheduler to pre-warm HPC allocations and stage DFT inputs speculatively while novelty scoring completes, hiding queue latency.

---

# DP-GEN (Deep Potential GENerator)
## Material
- Paper link: https://arxiv.org/abs/1910.12690 (Wang et al., *Computer Physics Communications* 2020) and follow-ups; project umbrella at https://github.com/deepmodeling
- Code link: https://github.com/deepmodeling/dpgen (active learning loop) plus https://github.com/deepmodeling/deepmd-kit (potentials) and the more recent https://github.com/deepmodeling/deepmd-gnn (NequIP/MACE plugin). LLM-wrapped variant: https://arxiv.org/abs/2509.21647 ("Automated Machine Learning Pipeline for Training MLIPs", Sept 2025).

## Overview. Summarize this workflow in a few sentences.
DP-GEN is a concurrent-learning platform for training machine-learned interatomic potentials (DeePMD, NequIP, MACE) by iterating exploration → labelling → training. In each cycle hundreds-to-thousands of MD simulations using the current-generation potential probe configuration space (LAMMPS / GROMACS / AMBER); high-uncertainty configurations are flagged, sent to DFT codes (VASP, CP2K, PWSCF, Gaussian, …) for ab-initio labelling, then absorbed into a new training round. It is the canonical open active-learning loop for atomistic ML potentials and is in heavy use across catalysis, battery materials, and biomolecular systems.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong on the inference/compute axes, partial on the agentic axis.** It has an explicit dynamic DAG (the iteration count and per-iteration sample size adapt to potential uncertainty), thousands of batched trained-model inference calls per cycle (every MD timestep is a potential evaluation, plus committee-uncertainty inference), DFT compute as a separate heavy bottleneck, and IO movement of trajectories between simulation, labelling, and training stages. Missing: it is *not* an LLM-driven agent in the modern "autonomous scientist" sense — agents here are Python orchestrators rather than reasoning LLMs. The user's brief allows this if the workflow covers the rest of the criteria, which it strongly does.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
DP-GEN itself is a deterministic concurrent-learning controller, not an LLM agent. However, a recent extension (Sept 2025: "Automated Machine Learning Pipeline: Large Language Models-Assisted Automated Dataset Generation for Training Machine-Learned Interatomic Potentials", https://arxiv.org/abs/2509.21647 — Lahouari, Rogal, Tuckerman) wraps DP-GEN-style loops with LLM agents that **select DFT codes, prepare inputs, and convert outputs** for MLIP training (validated on acridine polymorphs at ~1.7 meV/atom and ~7.0 meV/Å). If the user wants an LLM-driven layer, that variant is the cleanest entry point. The pattern is planner + tool-use + reflection over a fixed concurrent-learning core.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes — MD trajectories of hundreds of thousands of frames per simulation × hundreds of simulations per cycle generate hundreds of GB to multiple TB of trajectory data per cycle. These need to be filtered (uncertainty-screened), the surviving frames shipped to DFT input directories, and labelled outputs aggregated back into a training set. The trajectory and label staging is genuinely IO-bound and benefits from staged storage.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
Yes — the canonical pattern-(a) workflow.

- **Pattern (a) — trained-model batched inference (dominant)**: every MD step calls the trained MLIP (forces + energies); a single 1-ns simulation at 1 fs is 10⁶ inference calls; a cycle with 100 simulations is 10⁸ calls. A 4-model committee inflates this 4×. On modern GPU MLIP backends (DeePMD-kit, MACE, Allegro) these are batched per atom-neighbourlist and the inference cost dominates the cycle's wall time alongside DFT labelling.
- **Pattern (b) — LLM/agent calls**: zero in core DP-GEN. The Sept-2025 LLM-wrapped variant (arXiv 2509.21647) adds an LLM controller that picks DFT parameters, codes, and stopping criteria — likely tens to low hundreds of LLM calls per cycle, negligible against pattern (a).

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes — DFT labelling. Each high-uncertainty configuration triggers a self-consistent-field DFT calculation (VASP/CP2K/Gaussian) costing minutes-to-hours per frame; cycles typically label 10³–10⁴ frames; a campaign over many cycles consumes millions of CPU-hours. This is a strict separate bottleneck from MLIP inference and is the classic HPC workload.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
Dynamic iterative refinement with adaptive fan-out. Each cycle is conceptually fan-out (many MD trajectories from current potential) → uncertainty filter → fan-in (selected frames) → fan-out (parallel DFT labelling) → fan-in (training-set update + retrain). The number of cycles, the size of the explored ensemble, and the convergence criterion are all set by uncertainty metrics — i.e., the DAG re-shapes itself between cycles.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Moderate.** Excellent at the dispatcher level — `dpdispatcher` natively supports SLURM/PBS/LSF/cloud via `machine.json` examples (`examples/machine/DeePMD-kit-1.x/machine-slurm-qe.json`, `machine-lsf-slurm-cp2k.json`, `machine-pbs-gaussian.json`) which configure SBATCH from *within* the Python process. But the active-learning loop is one Python `while` in one process: `dpgen/generator/run.py:4966 run_iter(param_file, machine_file)` dispatches 9 sub-stages (`make_train`, `run_train`, `post_train`, `make_model_devi`, `run_model_devi`, `post_model_devi`, `make_fp`, `run_fp`, `post_fp`) as **in-process function calls** via an `if jj == N` ladder (lines 5028-5063). They are not exposed as CLI subcommands; the only `dpgen` subcommands are `init_surf|init_bulk|init_reaction|run|run/report|collect|simplify|autotest|db|gui` (`dpgen/main.py`) — only `autotest` exposes `make|run|post` phases. Canonical command is the monolithic `dpgen run param.json machine.json`. No Snakefile/Nextflow. Externalizing stages requires forking `run_iter()` or calling `make_*/run_*/post_*` from a custom driver. (Note: the AMLP variant at `adamlaho/AMLP` is *worse* — two monolithic 5600-line scripts with interactive-menu stage selection.) See `orchestration_readiness_audit_1.md` §3, §6.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Adds a **simulation-driven, uncertainty-gated active-learning loop** with a clean separation of (a) thousands-of-batched-MLIP-calls inference, (b) hundreds-of-DFT compute jobs, and (c) bursty trajectory IO. Distinct from GenoMAS (LLM code rewriting), SRAgent (data-curation crawler), and SciLink (LLM-novelty-gated HPC fan-out): here the dynamic gate is *model uncertainty over physical configurations*, not literature novelty or code error. This is the cleanest possible test case for hybrid HPC+cloud co-scheduling because each stage exercises a different bottleneck.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
Excellent HPC fit and explicitly designed for it — DP-GEN ships Slurm/PBS/LSF dispatch backends out of the box. GPUs accelerate MLIP training and inference; CPUs (or GPUs for plane-wave codes with GPU support) handle DFT. The LLM-wrapped variants benefit from cloud LLM endpoints driving an HPC-resident DP-GEN core, which is the literal hybrid HPC+cloud scenario the user wants to optimise.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
(1) Trajectory triage — most frames are uninteresting; pushing the uncertainty filter inline with MD (rather than post-hoc) saves IO; (2) DFT scheduling — heterogeneous frame difficulty means strict FIFO is suboptimal; predictive cost models can pack jobs better; (3) speculative training — start retraining on partial new labels rather than waiting for the full batch; (4) cloud-LLM-driven DFT-parameter selection (per the AMLP paper) layered on top is a natural place for the LLM agent to inject reasoning without sitting on the critical path of HPC compute.

---

# cryoAgent
## Material
- Paper link: https://www.biorxiv.org/content/10.64898/2026.04.16.718662v1 (bioRxiv, posted 2026-04-20 — verified; title: "cryoAgent: An agentic workflow for robust and adaptive end-to-end cryo-EM image processing"). DOI prefix `10.64898` is bioRxiv's newer openRxiv-stewardship prefix (introduced 2025-12-01), not a typo.
- Code link: Not surfaced via web search — likely listed in the paper PDF, which still needs direct verification (bioRxiv full-text fetch returned 403 in the verification pass)

## Overview. Summarize this workflow in a few sentences.
cryoAgent is a 2026 bioRxiv preprint introducing an LLM-driven agentic workflow for end-to-end cryo-electron-microscopy image processing — micrograph QC, particle picking, 2D classification, ab initio reconstruction, refinement, and heterogeneity analysis. It wraps existing cryo-EM tools (RELION/cryoSPARC/cryoDRGN-style modules and likely a foundation model such as Cryo-IEF for embeddings) under an adaptive controller that detects failures, swaps tools, retries with different parameters, and reports unexpected structural states without requiring human intervention. The abstract claims it improves reconstruction quality across diverse datasets, identifies a previously unreported structural state, and outperforms state-of-the-art automated workflows.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Drop** — no public code located despite exhaustive multi-channel search (May 2026). See `orchestration_readiness_audit_1.md` §7 for the full search trace. Re-check in 3–6 months if v2 of the preprint ships code. Architectural fit (if/when code becomes available) was rated **Strong** for the criteria the user cares about most: cryo-EM is the canonical "millions of batched trained-model calls per dataset" workload (particle picking and per-particle pose-encoding inference at the 10⁵–10⁷ scale) and the workflow is genuinely adaptive (dynamic DAG with retry/swap). Multi-stage with a clean mix of IO-bound (raw movie ingest) and compute-bound (3D refinement) phases. The architectural assessment below is preserved for context, but the code blocker is the hard constraint for this PoC round.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — single LLM-driven agent (or small set of specialised sub-agents) following a tool-use + reflection pattern. The agent picks the next cryo-EM tool to invoke, parses its output, evaluates quality (resolution, FSC curves, 2D class quality), and either continues the pipeline or backtracks to a different parameter set / different algorithm. Distinct from a static RELION/cryoSPARC pipeline because the *order and identity* of tools is decided by the agent at run time.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes — heavily so. A typical cryo-EM dataset is 5–50 TB of raw movies; the early stages (motion correction, CTF estimation, particle extraction) are dominated by streaming reads/writes of these movies. An EMPIAR dataset can require shipping multi-terabyte volumes between storage and GPU nodes — a textbook IO-bound stage that hybrid HPC/cloud orchestration must minimise.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
Yes — pattern (a) dominates by orders of magnitude over pattern (b).

- **Pattern (a) — trained-model batched inference (overwhelmingly dominant)**: particle picking runs a trained CNN/transformer over each micrograph (10⁴–10⁵ micrographs) and emits 10⁵–10⁷ candidate particles. Foundation models like Cryo-IEF compute per-particle embeddings (10⁵–10⁷ forward passes, batched on GPU). Neural ab-initio reconstructors (cryoDRGN, CryoNeRF) do amortised pose-encoding inference per particle, again batched. Each of these stages exercises 10⁶+ batched forward passes per dataset — exactly the canonical pattern.
- **Pattern (b) — LLM/agent calls**: light. The LLM orchestrator picks tools, parses outputs, and decides retries — likely tens to low hundreds of LLM calls per dataset, dwarfed by pattern (a) by 4+ orders of magnitude.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes — 3D refinement and high-resolution reconstruction (expectation-maximisation in real space, gradient-descent refinement of CTF/pose) are GPU-heavy and can run for hours-to-days per dataset. This is a separate bottleneck from the inference stage: refinement has small per-iteration computation but many sequential iterations with synchronisation, while inference is many independent passes.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
Dynamic DAG with **conditional retry/swap and heterogeneity branching**. The skeleton is roughly linear (movies → micrographs → particles → 2D → 3D) but the agent can fork (e.g., 3D classification reveals two conformational states → spawn parallel refinements) and can replay earlier stages with different tools when quality metrics fail. Iterative refinement with FSC-gated termination.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Cannot audit — no public code located despite exhaustive multi-channel search (May 2026).** Drop until v2 of the preprint ships code. See `orchestration_readiness_audit_1.md` §7 for the full search trace and policy-friction note.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Brings genuine **per-particle batched inference at 10⁶+ scale** that none of the existing three has, plus IO-bound terabyte-scale movie streaming as the early bottleneck — a different IO profile from SRAgent's API-rate-limited crawler. The agent's swap-tool-on-failure pattern is also distinct from GenoMAS's code-rewriting and SciLink's HPC fan-out: it is *tool selection* under quality feedback rather than code generation or HPC dispatching.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
Strong HPC fit. Cryo-EM workflows already run on Slurm clusters, are GPU-heavy (multi-A100/H100 per refinement), and cleanly containerise (RELION/cryoSPARC have published containers). Cloud is reasonable for the LLM-orchestration brain and for short bursty inference, but the multi-TB movie data favours keeping compute close to storage — i.e., Deception. External APIs: only the LLM provider for the orchestrator.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
(1) Movie staging — pre-fetch and decompress in parallel with motion correction; (2) particle-embedding inference — dynamic batching across GPUs and pipeline overlap with refinement; (3) speculative branching — when 3D classification looks unstable, eagerly launch alternative-K-class refinements without waiting for the agent's decision; (4) checkpointed retry — when the agent decides to swap tools, reuse intermediate particle stacks rather than rerunning extraction. The agent's reflection step itself should be cheap LLM work on cloud while compute lives on HPC.

---

# AI Scientist v2 (Sakana AI)
## Material
- Paper link: https://arxiv.org/abs/2504.08066
- Code link: https://github.com/SakanaAI/AI-Scientist-v2

## Overview. Summarize this workflow in a few sentences.
AI Scientist v2 is an open-source agentic system that runs the full ML-research lifecycle: an experiment-manager agent expands a best-first agentic *tree search* over candidate research directions; each node spawns LLM-written code that trains and evaluates ML models on real datasets; results are inspected by a vision-language critique agent; surviving branches eventually feed manuscript and review agents. Notably, one v2-produced manuscript passed peer review at an ICLR workshop, the first such case for a fully autonomous pipeline.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong** under the updated criterion 3. Strongly satisfies the dynamic-DAG criterion (best-first tree search is the *most* dynamic of any candidate considered), the compute-intensive criterion (each node trains a model on GPUs), and parallel-execution requirements (configurable num_workers expanding nodes concurrently). It is genuinely agentic with multiple specialised roles and a vision-language reflection step. Inference-intensive primarily under **pattern (b)**: thousands of LLM calls per run for code generation, debugging, vision-language critique, manuscript writing, and review (~$15–20 LLM spend per run) make LLM-call cost the dominant non-GPU cost. Pattern (a) is *technically* present (per-node training + eval = many forward passes through the model) but unconventional because the model is freshly trained per node rather than a fixed pretrained predictor invoked thousands of times — different in flavour from MLIP/cryo-EM batched inference.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — multi-agent. Roles include: an *experiment-manager* agent driving best-first tree search; *coding/debugging* agents that write training/eval scripts and iteratively fix failures up to `max_debug_depth`; a *vision-language critique* agent that inspects plots and figures and feeds back qualitative judgement; *literature-search* agents querying Semantic Scholar; *writeup* and *review* agents producing the final manuscript and a reviewer-style critique. Patterns: planning, tool-use, reflection, parallel multi-agent coordination, and tree-search expansion.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Modest. Each tree node downloads/uses an ML benchmark dataset (CIFAR-, GLUE-, custom-scale), and the literature agents pull paper metadata and abstracts from Semantic Scholar — light IO compared to A-Lab or cryoAgent. Data movement matters mostly for keeping per-worker dataset shards local to GPU.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
Yes — pattern (b) is the dominant inference workload here; pattern (a) is unconventional.

- **Pattern (b) — high-volume LLM/agent calls (dominant)**: coding, debugging, vision-language critique, manuscript writing, and review agents drive thousands of LLM calls per run across roughly 21 expanded nodes × 3 workers. Reported run cost is ~$15–20 in LLM spend per workflow run, on top of GPU cost. Under the updated criterion this is squarely inference-intensive.
- **Pattern (a) — trained-model batched inference (unconventional partial)**: each tree node *trains a fresh model* and then *evaluates* it (10⁶–10⁹ forward passes per node), but the model is freshly trained per node rather than a fixed pretrained predictor invoked thousands of times. Materially different from MLIP/cryo-EM batched inference; pattern (a) is technically present but in a non-canonical form.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes — every node does GPU training, with CUDA memory and time per node being the dominant cost. The README explicitly notes Linux+NVIDIA-CUDA+PyTorch and CUDA-memory constraints. A v2 run averages around $15–20 of cloud LLM cost plus the underlying GPU cost.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**Most dynamic of any candidate.** A best-first tree-search DAG: at each step the manager picks the most promising frontier node, expands it into children, evaluates them in parallel via num_workers, prunes failures (gated by `debug_prob` and `max_debug_depth`), and repeats. The tree topology, depth, branching, and termination are entirely outcome-driven.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Moderate.** Configurable in-process tree search via `launch_scientist_bfts.py` driven by `bfts_config.yaml` (`num_workers`, `steps`, `max_debug_depth`, `debug_prob`, `num_drafts`). Distinct top-level scripts for ideation (`perform_ideation_temp_free.py`) and main run, with outputs in timestamped experiment folders + tree visualization + generated PDF. **No SLURM/Kubernetes/Nextflow/Snakemake scheduler backend.** Coarse-wrap SLURM submission of the whole run to a single GPU node is straightforward; finer per-node-tree-search-worker-as-batch-job would require adapting `ai_scientist/treesearch/` workers. See `orchestration_readiness_audit_1.md` §5.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Adds an explicit **best-first tree-search DAG** with parallel node expansion and reflection-based pruning — a fundamentally different shape from A-Lab's closed-loop, cryoAgent's tool-swap pipeline, DP-GEN's iterative concurrent-learning, GenoMAS's code-retract/replay, SRAgent's crawler, and SciLink's LLM-gated fan-out. It is also the only candidate where both *the work being done* and *the structure of the search* are LLM-generated, which stresses speculative scheduling and node-level checkpointing in a unique way.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
Both. The LLM agents must run against external APIs (OpenAI / Anthropic / Gemini / Bedrock), so the orchestrator wants outbound internet — natural cloud placement. The per-node training jobs are self-contained PyTorch GPU jobs and map directly to Deception batch slots. Hybrid scheduling is a clean fit: cloud holds the tree-search controller and LLM brains, HPC executes node training in parallel.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
(1) Tree-search frontier scheduling — the BFTS scheduler currently assumes homogeneous worker cost; predictive run-time models could let the manager prefer cheap-to-evaluate nodes when the budget is tight; (2) speculative parallelism — expand more children than `num_workers` and let the cluster preempt losers as their critique arrives; (3) checkpoint-warm starts — siblings of a pruned node often share most of a training trajectory and should reuse weights; (4) decouple LLM-reflection latency (cloud) from GPU-training latency (HPC) using async pipelines so the manager never blocks; (5) cache the vision-language critique embeddings so similar plots cost less.

---

# FlowAgent
## Material
- Paper link: https://www.biorxiv.org/content/10.1101/2025.03.06.641728v1 (Philpott, Kurjan, Cribbs, March 2025)
- Code link: https://github.com/EnteloBio/flowagent (GPLv3, 16 stars, last push 2026-04-28 — verified active)
- Documentation: https://entelobio.github.io/flowagent/

## Overview. Summarize this workflow in a few sentences.
FlowAgent is an LLM-driven framework that turns natural-language prompts into executable bioinformatics pipelines. A `PipelinePlanner` agent emits a structured `WorkflowPlan` DAG; a `WorkflowExecutor` dispatches stages over six pluggable backends (local, SLURM via raw `sbatch`, cgat-core, DRMAA for SGE/TORQUE, Kubernetes, plus delegation to Nextflow/Snakemake); an LLM-driven error-recovery loop patches failed stages and resumes from checkpoints. Built-in presets cover RNA-seq (Kallisto/STAR), ChIP-seq, ATAC-seq, Hi-C, and scRNA-seq.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Partial candidate, distinct value as the only HPC-native workflow generator in the set.** Strongest aspect: (5) **distinct dynamic DAG** with first-class SLURM + Kubernetes + Nextflow/Snakemake backends — unique among the candidates. Satisfied: (2) **mixed bottleneck** (delegated to user pipelines: Kallisto/STAR are IO+compute-heavy). Partial: (1) **agentic** — the "multi-agent" framing is shallow (planner + executor + recovery is closer to a single role-prompted agent loop than true multi-agent coordination); (3) **inference-(b)** — tens to hundreds of LLM calls per run, only thousands in error-heavy cases. Not satisfied: pattern (a) trained-model batched inference (none inside FlowAgent itself).

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — three role-specialized loops in a single agent process: a `PipelinePlanner` (`flowagent/core/pipeline_planner.py`) turning NL prompt into a structured workflow DAG; a `WorkflowExecutor` (`flowagent/core/workflow_executor.py`) dispatching steps over the chosen backend; an LLM-driven error-recovery loop patching failing steps. Custom tool-calling agent loop in `flowagent/core/agent_loop.py` — **not LangGraph or AutoGen**. Pluggable LLM providers (OpenAI/Anthropic/Google/Ollama).

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes, but **delegated to the user's pipeline**. RNA-seq runs move FASTQ → BAM → counts (10s–100s of GB per sample); ATAC-seq, Hi-C, scRNA-seq similar. FlowAgent itself doesn't move data — it generates the SLURM/cgat/Nextflow steps that do.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
- **Pattern (a) — none inside FlowAgent.** It orchestrates classical bioinformatics tools (Kallisto, STAR, FastQC, MultiQC); doesn't embed batched ML inference.
- **Pattern (b) — low-to-moderate.** Architecture is plan-then-execute with LLM error-recovery only on failure; the README explicitly highlights presets that produce reproducible plans **without an LLM call**. Estimated tens of LLM calls per typical run, hundreds in error-heavy cases — not thousands. Inference is *not* the dominant cost; the underlying bioinformatics tools are.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes, but **in the user's chosen pipeline**, not in FlowAgent. RNA-seq alignment, peak calling, variant calling — all CPU/RAM-bound. FlowAgent's contribution is scheduling and resilience.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**Static-to-mildly-dynamic.** The LLM emits a structured `WorkflowPlan` DAG up front; "DAG-aware scheduling" runs independent steps in parallel; dynamism comes from LLM error-recovery patching failed steps and from smart-resume on checkpoints. Shape resembles classic bioinformatics fan-out per sample → fan-in for joint analysis.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Excellent — strongest example of the orchestration interface style we want.** Five real executors in `flowagent/core/executors.py`: LocalExecutor (line 81), CGATExecutor (line 144 — cgat-core/DRMAA), HPCExecutor (line 257 — SLURM via cgatcore at line 272, SGE/TORQUE via raw `drmaa.Session()` at line 276), KubernetesExecutor (line 417 — `k8s_client.BatchV1Api`), plus raw `sbatch` shell submission in `flowagent/core/executor.py:193-222`. Nextflow/Snakemake delegating wrappers in `flowagent/core/executor_factory.py:25,82`; pipeline-file generation in `flowagent/core/pipeline_generator/{nextflow,snakemake}_generator.py`. Genuine LLM agents in `flowagent/agents/llm_agent.py:16` and tool-calling loop in `flowagent/core/agent_loop.py:224 run_agent_loop`. Bundled domain workflows in `flowagent/presets/catalog.py`: rnaseq-kallisto, rnaseq-star, chipseq. **FlowAgent itself is the orchestration interface** — clearest example in the candidate set. See `orchestration_readiness_audit_1.md` §1.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Adds a **"natural-language-prompted pipeline generation with HPC-native execution and LLM-patch error recovery"** pattern. Versus GenoMAS (code-rewriting backtracks), SRAgent (continuous data-curation crawler), SciLink (LLM-gated HPC fan-out), and DP-GEN (uncertainty-gated active learning), FlowAgent's distinct contribution is **a workflow generator that targets six concrete HPC/cloud backends** — making it the cleanest test bed for hybrid-scheduling experiments where the workflow itself is generated dynamically.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
**Strongest fit of any candidate, Deception-deployable today.** Native SLURM (raw `sbatch`), cgat-core, DRMAA (SGE/TORQUE), Kubernetes, plus delegation to Nextflow/Snakemake. Python 3.10+, LLM provider keys or local Ollama, optional HPC/Kubernetes dependencies.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
1. **Backend-comparison benchmark**: run identical prompts across local, SLURM, Kubernetes, Nextflow, Snakemake — directly measures workflow-engine overhead and scheduling differences.
2. **LLM error-recovery latency**: failure-triggered LLM calls block the DAG; predictive pre-fetch / pre-warming could hide the latency.
3. **Generated-pipeline caching**: same prompt → same plan; a workflow-fragment cache amortizes generation cost across runs.
4. **Resource-aware planning**: prompt the LLM to size resource requests based on input scale (read counts, file sizes).
5. **Cloud-vs-HPC routing**: cheap LLM-bound planning on cloud, IO/compute-heavy stages on Deception.

---

# A-Lab (Berkeley Autonomous Laboratory)
## Material
- Paper link: https://www.nature.com/articles/s41586-023-06734-w
- Code link: https://github.com/CederGroupHub/alabos (`AlabOS` orchestrator — Python workflow-management framework for A-Lab, described in arXiv 2405.13930, Fei et al. 2024); sibling repos `alab_control` and `alab_gpss_public` under https://github.com/CederGroupHub; synthesis-target screener at https://github.com/mattmcdermott/novel-materials-screening

## Overview. Summarize this workflow in a few sentences.
A-Lab is an autonomous closed-loop laboratory at Lawrence Berkeley National Lab that synthesises and characterises new inorganic powders end-to-end with robotic arms, balances, furnaces, and an X-ray diffractometer. Over a 17-day campaign it realised **36 successful syntheses out of 57 proposed targets** (Szymanski et al., Nature 2023; manual XRD reanalysis later suggested 67–70% achievable). The system fuses (1) DFT-screened thermodynamics, (2) a literature-trained ML model that proposes synthesis recipes from text-mined data, (3) an ML-based XRD interpreter, and (4) an active-learning controller that updates parameters when a synthesis fails and reschedules.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Partial candidate.** Multi-component decision system in the systems sense (satisfied), heavy data-IO from instruments, NLP-based recipe generation, and ML-based pattern recognition over many XRD scans (partial pattern (a) batching), DFT pre-screening (compute-intensive, satisfied), and a genuinely sensor-driven dynamic DAG distinct from the existing three (satisfied). Code availability: `AlabOS` orchestrator is open-source at https://github.com/CederGroupHub/alabos (published in arXiv 2405.13930, Fei et al. 2024); whether AlabOS exactly matches the orchestrator used in the original 17-day Nature 2023 campaign or was generalized afterwards is not clear from the source. Pattern (a) "thousands of batched trained-model calls per stage" criterion is partial — XRD interpretation and recipe scoring run hundreds of model calls per campaign rather than thousands per single stage. Pattern (b) is essentially zero — A-Lab predates the LLM-agent boom; orchestration is rule/surrogate-based Python/control-system code, not LLM-driven.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — A-Lab is multi-agent in the systems sense (a swarm of orchestrated software controllers and robotic actuators). A planning agent selects targets from a precomputed thermodynamic database, a recipe-generation NLP model proposes precursors and heating schedules, a robotic execution scheduler dispatches dosing/grinding/firing tasks across instruments, a characterisation agent triggers XRD scans, an interpretation agent uses Rietveld + ML pattern matching to label phases, and an active-learning meta-agent decides whether a target is "made," "needs another attempt with new parameters," or "abandon." The pattern is a hierarchical planner + tool-use + reflection (failure analysis triggers parameter updates).

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Yes — substantial sensor IO. Each XRD scan is a 1D pattern of a few thousand intensity points; each campaign produced hundreds of scans, each ingested, normalised, baseline-corrected, and queried against the ICSD. The recipe-generation step runs RAG-style queries over a text-mined corpus of ~30k synthesis paragraphs. Robotic telemetry (mass, temperature, image streams from cameras) is logged continuously. IO is bounded by instrument throughput rather than network, but data movement between robotic platform, characterisation, and ML interpretation is a real bottleneck.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
Partial — multiple trained models are used but neither pattern is heavily exercised at the per-stage level.

- **Pattern (a) — trained-model batched inference**: three trained-model touchpoints — (i) the natural-language recipe model (fine-tuned on literature) proposing precursor/temperature combinations (hundreds of forward passes per target × 58 targets); (ii) an ML XRD-pattern classifier scoring observed patterns against candidate phases for every scan; (iii) Bayesian/active-learning surrogate models scoring parameter updates. None reaches "thousands per stage" the way an MLIP screen would; A-Lab is inference-broad rather than inference-deep.
- **Pattern (b) — LLM/agent calls**: minimal. A-Lab's "agents" are largely procedural Python orchestrators (the system predates the LLM-agent boom); decisions are rule-based and surrogate-driven, not LLM-driven, so cumulative LLM-call cost is essentially zero.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Yes — DFT energies for the candidate-target screen and for reaction-energy calculations along precursor decomposition pathways are precomputed at scale on HPC (the Materials Project ecosystem). For the 17-day campaign reported, tens of thousands of DFT total-energy and convex-hull lookups underpin target selection. This compute bottleneck is decoupled (preprocessing) from the live experimental loop, but in a "closed-loop discovery" extension it would re-enter as a periodic refresh step.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
Hierarchical fan-out + iterative refinement with **sensor-gated feedback**. The top level is a queue of targets (fan-out across robots). Each target follows synthesise → characterise → interpret → decide. The decide node may emit a new attempt with updated parameters (back-edge), terminate the target, or escalate to the human. Multiple targets execute concurrently, sharing instrument resources. The DAG mutates as failed syntheses spawn new branches, making this a sensor-driven dynamic DAG — distinct from GenoMAS's code-rewriting backtracks, SRAgent's data-curation crawler, and SciLink's HPC fan-out.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Strong on the software side; physical side blocks PoC deployment.** AlabOS (`CederGroupHub/alabos`, arXiv 2405.13930, Fei et al. 2024) is itself a modular workflow orchestrator with explicit task scheduling. Procedural multi-component agents are coordinated by AlabOS. The decision backbone (DFT screening, ML XRD interpretation, Bayesian active-learning) maps cleanly to a hybrid HPC+cloud setup, but A-Lab's value comes from the closed loop with synthesis/characterization hardware that lives in a specific lab — the robotic side cannot move to Deception. PoC deployment of the software layer is feasible; full closed-loop replication is not.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Adds a **physical-world closed loop with hard latency constraints** (a furnace heating step takes hours; a wash step takes minutes; an XRD scan minutes). Re-planning must respect ongoing physical processes. None of the existing three has this kind of resource scheduling under hard real-time constraints — a unique optimisation target for hybrid HPC+cloud orchestration where DFT/Bayesian-surrogate computation must finish before the next robot decision point.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
The robotic side cannot move to Deception, but the **decision-making backbone** (DFT screening, ML inference, Bayesian active-learning loop, recipe-NLP) maps cleanly onto a hybrid setup: HPC for DFT and surrogate retraining, cloud for the always-on orchestrator that talks to lab instruments via REST. Containerisation is straightforward (the CEDER group already publishes Docker-style deployment patterns). External data dependency: Materials Project / ICSD lookups.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
Bottlenecks are (1) latency between an XRD scan landing on disk and the interpreter/decision agent producing an action, (2) re-running DFT/active-learning ranking when a target fails, (3) recipe-NLP cold latency. Hybrid HPC+cloud opportunities: keep a pre-warmed pool of MLIP/DFT relaxation jobs on Deception so newly-failed targets can be re-scored within seconds; pre-fetch top-k alternative precursor sets so the cloud orchestrator never blocks on Materials Project queries; speculative pre-execution of plausible follow-up syntheses while the previous one is still in the furnace.

---

# El Agente Q
## Material
- Paper link: https://arxiv.org/abs/2505.02484 (Zou et al., U. Toronto / Vector / NVIDIA)
- Journal: https://doi.org/10.1016/j.matt.2025.102263 (Matter 2025)
- Code link: **No public agent code.** Found only `aspuru-guzik-group/ElAgenteEstructuralCaseStudies` (raw data outputs only). Roll-out via the elagente.ca alpha/beta program.

## Overview. Summarize this workflow in a few sentences.
El Agente Q is an LLM-based multi-agent system that dynamically generates and executes quantum-chemistry workflows from natural-language prompts. Hierarchical memory framework, flexible task decomposition, adaptive tool selection, autonomous file handling/submission, in-situ debugging, and post-analysis. Reports >87% task success on 6 university-style exercises plus 2 case studies.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong architectural fit, gated by code availability.** Of the no-code candidates this is the most interesting for our project: quantum-chemistry workflows are a textbook HPC workload (DFT, geometry optimization, TDDFT — minutes to hours per job on Deception), and an autonomous workflow generator that targets HPC clusters is exactly the dynamic-DAG-on-HPC scenario we want. Partial: (1) **agentic** confirmed (hierarchical multi-agent); the abstract does *not* confirm the sometimes-cited ">20 specialized agents" figure — flag as unverified pending PDF read. (3) **inference-(b)** plausible from architecture but uncosted in abstract. **Code blocker**: only data outputs released; agent code is on a closed alpha rollout.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — hierarchical multi-agent (per abstract). Roles include task decomposition, tool selection, file handling, submission, error recovery, post-analysis. Specific agent count not verified from the abstract; the ">20 agents" figure circulating online is unverified.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Moderate. QC workflows touch molecular structures, basis-set files, input decks, output logs, trajectories — files are tens of MB to GB per job, not repository-scale. Bottleneck is compute, not data movement.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
- **Pattern (b)** plausible (NL → multi-step QC workflow generation + error recovery + post-analysis = many LLM calls per session). Not quantified in the abstract.
- **Pattern (a)**: not present in core architecture. The dominant scientific workload is QC computation (DFT/TDDFT), not batched ML inference.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
**Yes, the dominant axis.** Quantum chemistry: geometry optimization, DFT, TDDFT, property prediction. Each job runs minutes to hours on HPC; multi-step workflows accumulate days of CPU/GPU time. Distinct from LLM-call cost.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**Dynamic hierarchical task-decomposition DAG.** NL prompt → decomposition → QC subtasks → tool calls → file handling → submission → error handling → post-analysis. Pattern: hierarchical agent delegation plus exception-driven repair, with HPC-sized work sitting at the leaves.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Cannot audit — no public agent code.** Only data outputs are public (`aspuru-guzik-group/ElAgenteEstructuralCaseStudies`); the agent codebase is on a closed alpha rollout (`elagente.ca`). Even if QC codes (Gaussian/ORCA/NWChem/Psi4) are HPC-native, the agent layer is not inspectable for stage modularity, dispatch, or SLURM compatibility. Deployment on Deception would require either waiting for public release or a clean-room reimplementation.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
**Strong complement to SciLink**: SciLink prepares materials simulations from observations, El Agente Q generates QC workflows from natural language. Together they bracket "physical-simulation HPC fan-out from LLM-driven planning" from two different scientific entry points.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
**Excellent HPC fit on paper, but no public code makes deployment a reimplementation effort.** QC codes (Gaussian, ORCA, NWChem, Psi4) all run on HPC; the LLM agent could run on a service node or cloud. Realistic Deception deployment requires either (a) waiting for public release, or (b) building a clean-room reimplementation around our own QC stack.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
Speculative until code is available. Potential angles: queue-state-aware agent decisions (don't submit a long job if the queue is full); checkpoint-resume failed calculations; route short calculations to cloud burst, large jobs to HPC; cache molecular intermediates across runs; expose the agent trace as a dynamic workflow graph for the scheduler to optimize.

---

# CellAgent
## Material
- Paper link: https://arxiv.org/abs/2407.09811 (Xiao, Liu, Zheng, Hao et al., 2024)
- ICLR 2026 poster: https://iclr.cc/virtual/2026/poster/10010902 (verified scheduled Apr 23, 2026)
- Project site: http://cell.agent4science.cn/ (web demo, not code host — ECONNREFUSED at fetch time)
- Code link: **No public source code surfaced via search — major blocker for Deception deployment.**

## Overview. Summarize this workflow in a few sentences.
CellAgent is an LLM-driven multi-agent framework for automated single-cell RNA-seq analysis (extended in the ICLR 2026 version to spatial transcriptomics). Coordinates planner / executor / evaluator agents with a hierarchical decision-making layer; iteratively optimizes tool/hyperparameter choice based on evaluator feedback.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Partial candidate, gated by code availability.** Architecturally interesting (multi-agent + iterative refinement over single-cell pipelines), and would diversify the set with a sibling to GenoMAS in single-cell rather than gene-trait association. **The code blocker is the hard constraint**: no public repo means deploying on Deception requires reimplementation, which contradicts the "code availability matters" rule from `Notes/initial_demands.md`.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes (per abstract): planner / executor / evaluator roles in a hierarchical decision-making mechanism; self-iterative optimization on tool and hyperparameter selection.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Plausibly yes — single-cell pipelines move count matrices, embeddings, integration outputs (10⁵–10⁶ cells × 10⁴ genes per dataset). Spatial transcriptomics adds hyperspectral dimension. Exact scale unverified without code.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
- **Pattern (b)**: plausible (multi-agent iterative tool/hyperparameter selection per dataset = many LLM calls). Not quantified in the abstract.
- **Pattern (a)**: possible if cell-type annotation uses scGPT/Geneformer-style foundation models, but the abstract doesn't confirm.

Both unverifiable without source.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Standard single-cell pipelines (QC, normalization, HVG selection, clustering, DE, annotation, spatial) — compute-bound for large cell counts. Implementation specifics unverified.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
Likely dynamic hierarchical iterative-refinement loop (NL task → plan → subtask → eval → revise). Self-optimizing analysis loop, similar in spirit to GenoMAS but for single-cell rather than tabular gene-trait data.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Cannot audit — no public source code.** Paper-only candidate (arXiv 2407.09811 + ICLR 2026 poster); project site `cell.agent4science.cn` is a web demo, not a code host. Stage modularity, dispatch mechanism, and SLURM compatibility cannot be verified. Reimplementation would be required for any Deception deployment.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Could complement GenoMAS (gene-trait code generation on tabular data) with single-cell + spatial analysis — but the value is gated by getting code access.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
**Unknown until code is available.** Likely needs scanpy/Squidpy/Seurat tooling, LLM API or local model, and large-cell-count datasets. HPC plausibly relevant; cloud needed for LLM APIs.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
Without code, only speculative — the project would have to start by reimplementing or contacting authors.

---

# PiFlow
## Material
- Paper link: https://arxiv.org/abs/2505.15047 (Pu, Lin, Chen, Westlake; preprint Feb 10 2026)
- Code link: https://github.com/amair-lab/PiFlow (CC-BY-NC-4.0, 43 stars, last push 2026-01-07)

## Overview. Summarize this workflow in a few sentences.
PiFlow is a principle-aware multi-agent framework treating scientific discovery as uncertainty reduction over a hypothesis–validation loop. Three named agents (Hypothesis A_H, Experiment A_E, Planner A_P) coordinate via group-chat with a Min-Max meta-controller. Evaluated on three domains via local DFT/ML surrogates: nanohelix optimization (4 geometric params, r²=0.98 surrogate), molecular bio-activity over 50K ChEMBL molecules (r²=0.91), superconductor T_c (r²=0.91). 24 budget steps per trajectory.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Weak candidate for this project.** Genuinely interesting science but the workload is a **tight LLM-driven optimization loop with low-volume local surrogate evaluation** — fails the mixed-bottleneck criterion (no IO-intensive stage, no compute-intensive stage at scale), and offers little for hybrid HPC/cloud scheduling research. Pattern (b): low (~100–300 LLM calls per trajectory; the paper itself frames token economy as a *win* not a workload axis to scale). Pattern (a): only ~24 surrogate calls per trajectory — far below the criterion's "many calls per stage". Documented for completeness; not recommended for the final 3–4.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — three named agents in `src/agents/`: Hypothesis (proposes candidates from accumulated principles), Experiment (calls the local surrogate evaluator), Planner (selects next-step strategy). Group-chat coordination via `src/group/manage.py`. Custom multi-agent system, not LangGraph. Base LLM is QwenMax.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
**No.** The only "data" is a small accumulating principle-outcome trajectory T_t. ChEMBL35 50K molecules is a candidate space, not a data-movement workload.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
- **Pattern (a) — partial.** Three local surrogate models (DFT-trained nanohelix, ChEMBL-trained bio-activity, superconductor T_c). Sec. 4.1: "high-fidelity surrogate models deployed locally, which serve as the primary evaluation tool." Called once per hypothesis per iteration → ~24 calls per trajectory. Far below "many batched calls per stage."
- **Pattern (b) — low.** With 24 budget steps × ~3 agents per step = ~100–300 LLM calls per trajectory. The paper claims 27% lower token cost vs vanilla agents — token economy is a stated win, not a workload to optimize.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
No — the surrogates are pre-trained and inference-cheap. Real lab/HPC validation is acknowledged in the paper as "prohibitively expensive" and not implemented.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**Iterative loop, not a wide DAG.** Hypothesis-Validation cycle steered by a Min-Max optimizer over an accumulating principle-outcome trajectory. Sequential agent group-chat with a meta-controller — fundamentally different from compute-heavy DAGs.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Weak.** Three named agents (Hypothesis / Experiment / Planner) in `src/agents/`, coordinated via group-chat in `src/group/manage.py`. **No HPC backend, no SLURM/Nextflow/Snakemake configuration, no scheduler integration** in repo or paper. Stage boundaries are conceptually clear but execution is in-process Python over local surrogate models. To wrap PiFlow in SLURM/cloud orchestration, the orchestration interface would have to be added from scratch — and the workload itself (~24 surrogate calls + ~100–300 LLM calls per trajectory) doesn't stress hybrid scheduling.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
None that meaningfully advances the candidate set. Its iterative principle-driven hypothesis search is interesting science but doesn't expose new HPC/cloud scheduling dimensions.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
**Weak fit.** No HPC backend mentioned in repo or paper. Could run as a single Python job on Deception but wouldn't stress hybrid scheduling.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
Limited. The interesting question — "what if the surrogate is replaced by a real HPC simulation?" — is exactly what the paper avoids; if explored, this becomes effectively a DP-GEN-style active-learning loop, which we already cover.

---

# ChemCrow
## Material
- Paper link: https://arxiv.org/abs/2304.05376 (Bran et al., 2023)
- Code link: https://github.com/ur-whitelab/chemcrow-public (899 stars — **inactive**, last commit 2024-12-19, no PyPI release in ~12 months)

## Overview. Summarize this workflow in a few sentences.
ChemCrow is a single-agent LangChain chemistry assistant that integrates 18 expert-designed chemistry tools (RDKit, paper-qa, PubChem, ChemSpace, RXN4Chem retrosynthesis, etc.). Some tools are omitted from the public repo due to API restrictions.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Weak candidate.** Single-agent LangChain ReAct loop, not multi-agent; one-shot tool calls per query rather than a workflow with mixed bottleneck stages; no batched ML inference; no HPC-relevant compute. Repo is inactive (last commit 2024-12-19). Use as a **lightweight chemistry-tool-use baseline only** — does not contribute a distinct dynamic DAG pattern to the candidate set. Listed for completeness, not recommended for the final 3–4.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Single-agent LangChain ReAct loop. `ChemCrow(model=...).run(query)` interface; agent picks tools per question. Not multi-agent.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
Limited — paper/molecule/database lookups; no large-scale data movement.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
- **Pattern (b)** marginal: a multi-step chemistry query may run a few-to-tens of ReAct steps. A one-off chemistry question does **not** qualify.
- **Pattern (a)**: only if optional self-hosted reaction prediction / retrosynthesis containers are used — and even then it's per-query, not batched at scale.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Limited (RDKit, optional reaction prediction). Not HPC-scale in the public package.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
Flat ReAct tool-use chain — not a distinct dynamic DAG pattern.

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Weak.** Single-agent LangChain ReAct loop — `ChemCrow(model=...).run(query)`. Notebook-style invocation with no scheduler-aware orchestration. Tools are invoked in-process by the ReAct loop; not designed for HPC scale. Repo inactive since 2024-12-19; no recent PyPI release. Wrapping in SLURM would mean submitting a whole ChemCrow query as a single batch job — no per-stage orchestration available.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Lightweight chemistry-tool-use baseline; minimal new value beyond the existing primary candidates.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
Easy laptop deployment (`pip install chemcrow`, OpenAI API key, optional SerpAPI, optional Docker containers with GPU support for local reaction prediction). HPC unnecessary unless self-hosted tools or large batch screens are added.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
Out of scope for our project. Potential but secondary: batch molecule queries, cache database/paper lookups, self-host prediction models, and wrap ChemCrow tool calls inside a larger workflow engine.

---

# HyperFlow / 1000genome-workflow-composer
## Material
- Engine repo: https://github.com/hyperflow-wms/hyperflow (Balis et al., AGH Krakow; HyperFlow WMS v1.8.0, Nov 2025 — actively maintained)
- Agentic composer repo: https://github.com/hyperflow-wms/1000genome-workflow (companion to the 2026 agentic paper; contains `workflow-composer/`)
- Paper (engine, FGCS 2016): Balis, "HyperFlow: A model of computation, programming approach and enactment engine for complex distributed workflows," *Future Generation Computer Systems*
- Paper (agentic layer, arXiv 2026-04): Balis, Orzechowski, Kica, Dygas, Kuszewski, "From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation," **arXiv:2604.21910**

## Overview. Summarize this workflow in a few sentences.
HyperFlow is a pair of related projects. **Core HyperFlow WMS** (Node.js) is a procedural JSON-based workflow engine — workflows are specified as a list of `processes` each invoking an external executable, with engine backends for Kubernetes / AWS Fargate / AWS Lambda / AMQP / Redis / REST / local. The **2026 Workflow Composer** companion (Python, in `1000genome-workflow/workflow-composer/`) wraps the engine with an LLM-driven agentic layer: four agent roles (Conductor / Workflow Composer / Deployment Service / Execution Sentinel) using LiteLLM + Instructor + Pydantic with Gemini 2.0 Flash by default. The Composer takes a natural-language research question, extracts a Pydantic-typed `ResearchIntent`, consults a markdown skill catalog (`workflow-composer/src/workflow_composer/skills/` — populations, genomic-regions, data-sources, research-contexts), and emits a `workflow.json` that core HyperFlow then runs. The published demo pipeline is **1000 Genomes** population genetics — the same workload the PI's group has prior static-pipeline experience with.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?
**Strong emerging candidate** after the orchestrability gate, with one clean gap. Satisfied: (1) agentic — four genuine LLM agent roles (Conductor / Composer / Deployment / Sentinel) implemented in `workflow-composer/src/workflow_composer/`; (2) modularity — JSON workflow spec where every `process` is a separate executable, ideal for SLURM/cloud orchestration; (5) distinct dynamic DAG — LLM-driven DAG composition from a skill catalog, a different "dynamic" axis than retraction or fan-out. Partial: (3) pattern (a) is essentially absent at the engine layer (engine just dispatches executables); pattern (b) is present in the Composer but uncosted in the paper. Gap: **no SLURM backend** — `grep -ri slurm` returns nothing in either repo; engine ships K8s/Fargate/Lambda/AMQP/Redis/REST. The gap is well-scoped (existing K8s/Fargate functions are ~100–200 LOC each) and would be a clean PoC contribution.

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.
Yes — four agent roles in `workflow-composer/src/workflow_composer/`. **Conductor** orchestrates the multi-agent pipeline. **Workflow Composer** (`interpretation/llm_interpreter.py`) extracts a Pydantic-typed `ResearchIntent` from natural language using LiteLLM + Instructor (default `gemini/gemini-2.0-flash`), then composes the workflow DAG by reading markdown skill files. **Deployment Service** emits the runnable `workflow.json` for the engine. **Execution Sentinel** monitors execution and feeds back errors. The skill catalog (`src/workflow_composer/skills/`) is a RAG-like mechanism — agent decisions are grounded by reading domain-specific markdown rather than embedding vectors. An `mcp_server.py` also exposes MCP integration. Core HyperFlow itself has no LLM/agent code (`grep -ri llm|agent|openai|anthropic` returns nothing in `hyperflow-wms/hyperflow`).

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.
The published demo workflow is the **1000 Genomes** population-genetics pipeline (chromosome-level VCFs → per-population subsets → frequency analyses → cross-population comparisons). Per-chromosome inputs are GBs; full-genome runs aggregate to ~100 GB+. The engine treats every stage as a syscommand reading/writing files — IO is bounded by file movement between stages, addressable by staged storage in production deployments.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.
- **Pattern (a) — none in the engine.** The engine dispatches user-supplied executables (e.g., bcftools, vcftools, plink for the 1000 Genomes demo) — no batched ML inference is built in.
- **Pattern (b) — present in the Composer, uncosted in the paper.** Composing a `workflow.json` from a natural-language research question requires several LLM calls per session (intent extraction, skill selection, DAG composition, possibly validation). The Execution Sentinel adds error-feedback LLM calls on stage failures. The paper does not quantify call volume or cost; this is the most important number to verify if we promote HyperFlow into a top-tier PoC slot.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.
Compute is delegated entirely to the user-supplied executables in each `process`. For the 1000 Genomes demo, individual stages (e.g., per-population subsetting, frequency calculations) are CPU/memory-bound but not GPU-bound. The architecture is agnostic to the compute profile — wrapping a DFT or MLIP step would be no different from wrapping a VCF tool from the engine's perspective.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?
**LLM-composed DAG with execution-time monitoring.** The LLM Composer assembles the DAG from a skill catalog before submission — once the `workflow.json` is emitted, the engine executes a fixed DAG. The Execution Sentinel adds error-driven re-planning, but the topology is not retracted/restructured at runtime in the GenoMAS sense. Net pattern: **LLM-composed static-per-run DAG with parameterized fan-out on data partitions** (per-chromosome, per-population) and exception-driven feedback. A meaningfully different "dynamic" axis from retraction (GenoMAS), novelty-gated fan-out (SciLink), or best-first tree search (AI Scientist v2).

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?
**Strong on modularity; missing SLURM backend.** JSON workflow spec where each `process` is a separate executable + args (e.g., `hyperflow/examples/Montage10k/workflow.json` invokes `mProjectPP` as a syscommand). Engine backends in `hyperflow/functions/`: `k8sCommand.js`, `awsFargateCommand.js`, `awsLambdaCommand.js`, `amqpCommand.js`, `redisCommand.js`, `RESTServiceCommand.js`, `commandLocalMock.js`. **`grep -ri slurm` returns nothing** — no SLURM backend on Deception. The gap is well-scoped: a new `functions/slurmCommand.js` returning an `sbatch` wrapper (~100–200 LOC, following the K8s/Fargate template) would close it. Composer + engine separation means we can write the SLURM backend without touching the agentic layer. Canonical run: Composer CLI (`workflow-composer compose "<NL question>"`) emits JSON → engine CLI (`hflow run workflow.json`) runs it. See `orchestration_readiness_audit_1.md` §8.

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?
Adds the **"LLM-composed workflow specification with engine-managed execution"** archetype, distinct from per-agent-step systems. Versus GenoMAS (retraction over agent code), SRAgent (continuous data-curation crawler), SciLink (LLM-novelty-gated HPC fan-out), DP-GEN (uncertainty-gated active learning), FlowAgent (LLM error-recovery patching), and AI Scientist v2 (best-first tree search), HyperFlow-Composer is unique in **separating LLM planning from execution semantics via a typed JSON contract**. The 1000 Genomes demo also gives us a clean "before/after" comparison against the PI's group's prior static-pipeline experience on the same workload.

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?
**Hybrid by construction; SLURM backend is the open work item.** Engine: Node.js + Redis (for state/queues); pluggable backends already cover Kubernetes and AWS Fargate/Lambda. Composer: Python 3.10+, `pip install workflow-composer[llm]`, requires LLM provider key (default Gemini 2.0 Flash). For Deception deployment we'd add a `slurmCommand.js` backend that emits `sbatch` scripts per `process`. The 1000 Genomes demo provides reference inputs/outputs to validate against. No GPU dependency at the engine layer; the Composer's LLM calls can target a PNNL-hosted endpoint or cloud Gemini.

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?
1. **Build the SLURM backend** — well-scoped, real contribution; opens Deception to all existing HyperFlow workflows in addition to the 1000 Genomes demo.
2. **Skill catalog extension** — HyperFlow's "skills" are markdown files; extending the catalog beyond 1000 Genomes (e.g., to materials simulation skills mirroring SciLink) tests whether the agentic-composer abstraction generalizes across scientific domains.
3. **Composer-engine asymmetry** — the Composer's LLM calls run in Python; the engine runs in Node.js. Cross-language state handoff via the JSON contract is clean but the deployment story for both sides on a single SLURM allocation is unverified — possible PoC contribution.
4. **Cross-cluster scheduling** — the existing K8s + Fargate + SLURM combination naturally exercises hybrid HPC+cloud scheduling; the Composer can be prompted to emit DAGs whose `process` definitions target different backends per stage, and a dynamic scheduler arbitrates placement.
5. **Compare against GenoMAS-style retraction** — HyperFlow's dynamism is in *composition*, not *retraction*. A research contribution would be augmenting the engine with retraction support, or comparing the two flavors of dynamism on the same scientific problem.

---

Other names surfaced during search but **not written up here** (worth a future deep-dive if more candidates needed): LAMMPS-Agents (RSC Digital Discovery 2026), Robin (FutureHouse), HoneyComb (arXiv 2409.00135), CRISPR-GPT, Coscientist (CMU).

---