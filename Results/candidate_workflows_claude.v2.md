# Candidate Workflows v2 — Search Results (May 11, 2026)

## Context

After the PI's `Notes/review_comments_1.md` clarified that FlowAgent and HyperFlow are workflow management systems rather than scientific workflows, this v2 file collects **new candidates** found by a parallel five-domain search (biology, chemistry/materials, physics/astronomy, climate/earth/engineering, cross-domain). Strict criteria applied to every entry:

1. **Is itself a scientific workflow** — has domain-specific scientific content.
2. **Contains LLM agents** — multi-agent or single-agent LLM-driven decision-making.
3. **Easy to orchestrate** — pipeline stages exposed as separate scripts/programs (not buried in one `main.py`).
4. **Easy to scale** — knobs to tune parallelism, nodes, tasks, input size.
5. **Public code available** — clonable repo we can audit.

22 candidates were inspected across the five domain agents. Of these, **4 land in Tier A** (recommended for deep audit + PoC), **11 land in Tier B** (strong runners-up), **5 in Tier C** (partial fits worth knowing about), and **6 are dropped** (no public code, or repo is a stub).

The 13 candidates from `candidate_workflows_claude.md` (GenoMAS, SciLink, DP-GEN, AI Scientist v2, A-Lab, PiFlow, ChemCrow, etc.) are NOT re-surveyed here — see that file. SRAgent remains skipped per PI directive.

---

# Tier A — Recommended for deep audit (top 4)

These four pass all five criteria with explicit code-path evidence for orchestration and scaling. They span four distinct scientific domains and four distinct DAG shapes, satisfying the "diversity of dynamic-DAG patterns" criterion from `Notes/initial_demands.md`.

## ChemReasoner

### Material
- Paper: [arXiv 2402.10980](https://arxiv.org/abs/2402.10980) (ICML 2024); earlier [arXiv 2310.14420](https://arxiv.org/abs/2310.14420) (EMNLP 2023 Findings). Authors: Sprueill, Edwards, Agarwal, Olarte, Sanyal, Ji, Choudhury (**PNNL + UIUC**).
- Code: [github.com/pnnl/chemreasoner](https://github.com/pnnl/chemreasoner) — 65 stars, last push 2026-03-25, Python.
- **PNNL-internal repo** — strongest political/practical path onto Deception.

### Overview
LLM-driven heuristic tree/beam search over a hypothesis space of heterogeneous catalysts (adsorbates × slab compositions), scored by a hybrid reward function combining an OCP GemNet GNN relaxation, optional DFT trajectories, and an LLM-judge. Validated for catalyst discovery (adsorption energies, reaction barriers).

### Selection fit
**Strong candidate** — scientific (catalyst discovery), driven by LLM agent search (`search/policy/{coherent_policy,reasoner_policy}.py`), with explicit scaling knobs, mixed bottleneck profile (LLM API + batched GNN inference + DFT trajectories + Redis-backed caching), and a PNNL provenance. Orchestration readiness is **partial** (see §below): GNN inference decoupled as an HTTP service, query axis embarrassingly parallel, but the search loop itself is monolithic — closer to DP-GEN than to SciLink.

### Agents
LLM-driven policy + reward functions. `search/policy/` proposes catalyst candidates (coherent / reasoner variants); `search/reward/{simulation_reward,llm_reward,atomistic_reward}` scores them. Not multi-agent in the AutoGen sense but a structured LLM-in-the-loop search.

### Data-intensive tasks
GNN relaxation outputs and DFT trajectories produce per-candidate atomistic data; Redis caches LLM call results.

### Inference-intensive tasks
- **Pattern (a)** — OCP GemNet GNN relaxations are batched (`--gnn-batch-size 40 --gnn-device cuda`); hundreds to thousands of batched forward passes per search trajectory.
- **Pattern (b)** — LLM proposal + LLM-reward calls every node; `--num-keep`/`--num-generate`/`--depth` directly multiply call count.

### Compute-intensive tasks
DFT trajectories on demand for selected candidates; GNN relaxation is GPU-heavy.

### DAG pattern
Beam search tree — width `--num-keep` × generation `--num-generate` × depth `--depth`. Dynamic: search expands only along promising branches.

### Orchestration readiness
**Mixed — corrected May 2026 after re-reading source.** Two-tier service decoupling plus an embarrassingly-parallel query axis, but the search itself is monolithic. Closer to DP-GEN's pattern (heavy compute dispatched out, AL loop in-process) than to SciLink's clean stage CLIs.

What's genuinely decoupled:
- `src/scripts/gnn_service.py` — **real Flask HTTP daemon** (listens on `--gnn-port`, exposes `/GemNet` POST endpoint, holds `StructureReward` model in memory). Schedule on Deception GPU node; search drivers call it from CPU nodes.
- `src/scripts/put_adsorption_into_db.py` — one-time DB seed (588 bytes; trivial prep stage).
- `--start-query` / `--end-query` slicing → embarrassingly parallel SLURM array across the dataset, zero code change.
- Redis cache + `test_parallel_llm.py` confirm concurrent search drivers can share LLM-call results.

What's NOT decoupled:
- `src/scripts/run_icml_queries.py` is a single Python process holding the whole beam tree in memory; the active loop (`while len(search) < args.depth: search.step_return()`, lines 256-282) calls LLM-propose → GNN-relax → score → expand as in-process function calls, not as separate jobs. Cannot checkpoint mid-iteration or schedule sub-stages independently without refactoring.
- `src/launch_scripts/run_icml.sh` is just `python put_adsorption_into_db.py && python run_icml_queries.py ...` — **not** a stage orchestrator; no `submit.sh`, no `submit_all.sh`. Starting the GNN service separately is implicit / manual.
- Failure recovery is one `try/except` around the whole query loop (line 280); no stage-level retry.

Modularity inside `search/{policy,reward,methods,state}/` is real at the Python-import level (~94 files) but those are library modules called from the single `run_icml_queries.py` process, not independent executables.

### Scaling knobs
All in `src/launch_scripts/run_icml.sh`: `--depth 5 --num-keep 6 --num-generate 8 --num-slab-samples 16 --num-adslab-samples 16 --gnn-batch-size 40 --gnn-device cuda --start-query/--end-query`. Beam-width × samples × queries × GNN-batch is fully tunable. `test_parallel_llm.py` + Redis cache support concurrent invocation.

### HPC/cloud feasibility
Decoupled GNN service (`gnn_service.py`) + LLM client makes the natural placement obvious: GNN service on Deception GPU node, LLM calls to cloud or local Ollama, DFT trajectories on Deception CPU/GPU pool. Redis bridges the layers.

### Candidate-set role
Adds a **PNNL-anchored catalyst-discovery agentic search** with explicit scaling knobs and a mixed IO+inference+compute profile. Distinct DAG = tree-search-with-batched-inference, complementary to GenoMAS (retraction) and SciLink (novelty-gated fan-out).

### Improvement opportunities
GNN service is single-instance; sharding it across Deception GPUs is a natural PoC contribution. Redis cache is local; turning it into a persistent multi-run store is another opportunity.

---

## BioMaster

### Material
- Paper: [bioRxiv 2025.01.23.634608](https://www.biorxiv.org/content/10.1101/2025.01.23.634608v1), 2025. Su et al. (ai4nucleome group).
- Code: [github.com/ai4nucleome/BioMaster](https://github.com/ai4nucleome/BioMaster) — 92 stars, last push 2025-10-23.

### Overview
Multi-agent bioinformatics pipeline generator: Plan / Task / Debug / Check agents emit a JSON plan plus a sequence of executable bash scripts that run domain tools (BWA, samtools, GATK, STAR, Salmon, MACS2, …) for end-to-end analyses across RNA-seq, ChIP-seq, scRNA-seq, spatial transcriptomics, Hi-C, nanopore, and microRNA pipelines.

### Selection fit
**Strong candidate** and the cleanest orchestration substrate I found. The Plan agent emits `PLAN.json` with explicit per-stage inputs/outputs; the system then writes one `.sh` per pipeline step (`output/001_PLAN.json`, `output/001_Step_2.sh`, `output/001_Step_3.sh`, …). The Check agent invokes each via `subprocess.run(["bash", path])`. Intercepting that `subprocess.run` and routing through `sbatch` (or a cloud job) is trivial.

### Agents
Four role-based LangChain agents in `agents/`:
- `Biomaster.py` — orchestrator (Plan agent).
- `CheckAgent.py` — quality / output validation.
- `ToolAgent.py` — domain tool selector.
- `Knowledge.py` — RAG over docs in `RAGadd/`.

### Data-intensive tasks
RNA-seq / ChIP-seq / scRNA-seq input FASTQs (10s of GB per sample). Hi-C and spatial-T scale larger. Output BAMs, count matrices, peak files — typical bioinformatics IO.

### Inference-intensive tasks
- **Pattern (a)** — none inside BioMaster; the agents orchestrate classical tools, not batched ML inference.
- **Pattern (b)** — Plan + Task + Debug + Check loop produces per-pipeline LLM-call counts in the tens to low hundreds; not the dominant cost.

### Compute-intensive tasks
Delegated to the user-supplied bioinformatics tools (STAR/BWA/MACS2/Salmon), which are CPU-heavy and naturally parallel.

### DAG pattern
Linear-with-debug-loop: Plan → sequence of Steps → Check → Debug retry on failure. Per-pipeline DAG is determined by the LLM-emitted `PLAN.json`; iteration depth depends on tool error patterns.

### Orchestration readiness
**Strong — verified by repo audit May 2026.** Per-step `.sh` files are real artifacts on disk: `agents/Biomaster.py:393-413 shell_writing` emits `{id}_Step_{i}.sh` per step. Confirmed `output/001_Step_1.sh` through `Step_5.sh` exist; `output/001_PLAN.json` declares `step_number`, `description`, `input_filename[]`, `output_filename[]`, `tools` per step. 35 reusable shell scripts in `scripts/`; two end-to-end examples (`examples/single-cell/`, `examples/WGS WES/`).

**Important nuance — iterative debug coupling.** `agents/Biomaster.py:527 execute_TASK` is co-evolving generate-and-run, not "plan once, schedule N independent jobs":
- For step `i`: TASK agent emits `Step_i.sh` → `subprocess.run(["bash", ...])` at line 631 → DEBUG agent reads stderr → may overwrite `Step_i.sh` with a corrected version → repeat up to `repeat` times.
- Step `i+1`'s TASK agent reads `get_all_files_in_output_folder()` (line 562) — the **actual files** produced by step i, not just step i's declared `output_filename`. So step i+1's emitted shell adapts to what step i actually produced at runtime.
- Implication: you can't pre-emit all N `.sh` files and submit them with `--dependency=afterok:JOBN` chaining. `executor: false` mode (line 617-619) is preview-only — it emits Step 1's shell but Step 2 won't have Step 1's actual outputs to reference.
- Clean integration path: modify `Biomaster.py:631` to `subprocess.run(["sbatch", "--wait", shell_script_path], capture_output=True)` and read the SLURM job log for actual stderr (sbatch's own stderr is just submission output). Estimated ~15-30 LOC patch — substantially less than Foam-Agent's ~150-LOC CLI-wrapper effort.

**Caveat — each emitted `.sh` runs `conda install -y` at runtime.** Verified in `output/001_Step_1.sh` (runs `conda install -y bwa`) and `output/001_Step_3.sh` (`conda install -y samtools`). For Deception this blocks naive deployment:
- Compute nodes typically have no internet egress → `conda install` will hang/fail.
- Repeated installs add minutes per step in conda dependency resolution.
- Non-deterministic versions across runs.
- Workarounds: pre-build a conda env with all common bio tools and modify TASK-agent prompts to use `conda activate <env>` instead of `conda install`; or use `module load`; or wrap in Singularity. Roughly comparable preflight effort to Foam-Agent's CLI wrapper.

### Scaling knobs
- YAML `config.yaml` controls input goal and `data.files[]` datalist.
- Multi-sample = run `python run.py config.yaml` N times with N config files (input-size knob).
- **Tool-level threading is NOT auto-generated.** Verified `001_Step_1.sh` runs `bwa mem` with NO `-t N` flag; `001_Step_3.sh` runs `samtools sort` with NO `-@ N` flag. The TASK agent only adds thread flags if the user's `goal` mentions parallelism.
- No built-in SLURM submitter; integration via the `subprocess.run(["bash", X])` swap described above.
- Multi-LLM backend: `main` / `tool` / `embedding` model slots in `config.yaml`; ollama support via `use_ollama: true` + `api.ollama.base_url`.

### HPC/cloud feasibility
Integration path: ~15-30 LOC patch at `Biomaster.py:631` to swap `bash` → `sbatch --wait` + fetch SLURM job stderr from the job log file. PLAN.json's declared inputs/outputs are useful for future dynamic-DAG scheduling work but not directly consumable as `--dependency=afterok` graph (because the runtime co-evolves steps with prior outputs). Conda-install preflight required before either path works on a node without egress.

### Candidate-set role
Adds an **LLM-emitted-bash-script bioinformatics pipeline** — closest agentic analog to the PI's prior 1000 Genomes work. Distinct DAG = LLM-composed linear-with-retry, complementary to GenoMAS's in-process retraction. The conda-install issue + iterative-debug coupling are concrete PoC research targets (both are exactly the kind of HPC-friction the distributed-workflow-agent project is meant to address).

### Improvement opportunities
- **Conda-preflight + prompt modification.** Pre-build a bio-tools conda env or container; rewrite TASK prompts to use `conda activate` / `module load` / `singularity exec` instead of `conda install`.
- **SLURM-aware subprocess swap** at `Biomaster.py:631`. ~15-30 LOC; clean upstream contribution.
- **Tool-threading auto-injection.** Modify TASK prompts to always include `-t $SLURM_CPUS_PER_TASK` (or equivalent) for tools that support threading. ~10 LOC of prompt changes.
- **Cross-step parallelism.** PLAN.json declares per-step inputs/outputs; a dependency-aware scheduler could fan out independent steps. Currently sequential.

---

## Foam-Agent

### Material
- Paper: [arXiv 2509.18178](https://arxiv.org/abs/2509.18178), 2025 (Foam-Agent 2.0). NeurIPS 2025 ML4PS Workshop. Pandey, Bhola et al. (RPI CSML).
- Code: [github.com/csml-rpi/Foam-Agent](https://github.com/csml-rpi/Foam-Agent) — 221 stars, last push 2026-04-09, v2.1.0.

### Overview
End-to-end CFD pipeline driven by a LangGraph multi-agent: natural-language CFD problem → auto-meshing → OpenFOAM case setup → simulation → error-correction loop → visualization. Up to 25 reviewer iterations per case. Built-in benchmark (FoamBench) with 110 reference tasks.

### Selection fit
**Strong candidate** — the *only* candidate I found with a built-in SLURM submission agent and an MPI-parallel scientific workload. Gives an immediate hybrid-cloud-vs-HPC scheduling story.

### Agents
Multi-agent LangGraph StateGraph with explicit nodes in `src/nodes/`:
- Planner, Meshing, InputWriter (with RAG over a FAISS index of OpenFOAM tutorials), **HPC-Runner**, Local-Runner, Reviewer, Visualization.
- LLM-based routing in `router_func.py` decides transitions.
- Supports OpenAI / Anthropic / Bedrock / Ollama backends.

### Data-intensive tasks
OpenFOAM case directories (mesh files, fields, dictionaries) — moderate IO per case but multiplied across FoamBench's 110 tasks.

### Inference-intensive tasks
- **Pattern (a)** — none inside Foam-Agent itself.
- **Pattern (b)** — Up to 25-iteration reviewer loop × N tasks × M LLM models in the benchmark; the planner + reviewer + RAG-retrieval are LLM-heavy.

### Compute-intensive tasks
OpenFOAM solvers (MPI-parallel; simpleFoam, pisoFoam, interFoam, etc.) — classical HPC CFD workload, runs minutes to hours per case.

### DAG pattern
Iterative refinement with error-driven retry. Planner → Meshing → InputWriter → Runner → Reviewer; if Reviewer rejects, loop back to InputWriter (up to 25× per case). Dynamic: iteration count depends on case complexity and tool errors.

### Orchestration readiness
**Partial — corrected May 2026 after deeper repo audit.** Modularity is real at the Python-import and MCP-protocol levels, but **no per-stage CLIs are shipped**. To carve stages into separate sbatch jobs, you must write a ~150-LOC wrapper (or operate a persistent MCP server + write a client).

What's there:

1. **LangGraph nodes** (in-process only) — 7 named nodes in `src/main.py:33-49`: `planner`, `meshing`, `input_writer`, `local_runner`, `hpc_runner`, `reviewer`, `visualization`. Conditional edges via `router_func.route_after_runner`. They run inside one Python process; no way to invoke them individually as separate processes.
2. **Services layer** — `src/services/*.py` separates pure compute helpers (`mesh.py`, `run_hpc.py`, `run_local.py`, `input_writer.py`, `plan.py`, `review.py`, `visualization.py`) from the LangGraph nodes. Reusable as Python imports but **no CLI surface**.
3. **MCP server with 6 callable per-stage tools** — `src/mcp/fastmcp_server.py` exposes `@mcp.tool(name="plan")` (line 82), `@mcp.tool(name="input_writer")` (149), `@mcp.tool(name="run")` (290), `@mcp.tool(name="review")` (368), `@mcp.tool(name="apply_fixes")` (455), `@mcp.tool(name="visualization")` (560). These are independent at the *protocol* level but live inside one server process; calling them from separate sbatch jobs requires either an MCP client (not shipped) or a fresh MCP server per call (wasteful — reloads FAISS / model state each time).

What's NOT there:
- **No per-stage CLI.** Only one user-facing entry point: `foambench_main.py` (91-line wrapper that shells out to `python src/main.py`). No `python -m foam_agent.plan`, no `--stage` flag, no `argparse` per stage.
- **No `sbatch --dependency=afterok:JOB1` chain shipped.** You'd write that yourself, which means you'd also write the per-stage CLI wrapper it depends on.
- **No SLURM/PBS/LSF scheduler module.** The only SLURM integration is `run_hpc.py`'s LLM-generated `submit_job.slurm` for the OpenFOAM solver run — there is no equivalent of SciLink's 504-line `scilink/hpc/scheduler.py`.

Comparison to SciLink: SciLink ships `scilink plan` / `scilink analyze` / `scilink simulate` / `scilink prepare_ff` as ready-to-sbatch CLIs. Foam-Agent doesn't have that today. For the PI's "carve into separate sbatch jobs" criterion, SciLink is the better example; Foam-Agent earns its rank on **native SLURM submission inside the engine** + **LangGraph/MCP modularity** that you can build on, not on shipped per-stage CLIs.

Minimum effort to fill the gap: ~150 LOC for a `foam_agent/cli/stage.py` that exposes each service-layer function as a subcommand (`plan` / `input-writer` / `run` / `review` / `apply-fixes` / `visualization`) with `--case-dir` for state-passing via shared filesystem. Obvious upstream PR — the modularity is there, the CLI bridge isn't.

### Scaling knobs
**Built-in HPC support** (unique among scientific-workflow candidates):
- `src/services/run_hpc.py:11 create_slurm_script` with `cluster_info` dict carrying `account_number` / `partition` / `nodes` / `ntasks_per_node` knobs.
- `src/services/run_hpc.py:155 submit_slurm_job` → real `subprocess.run(["sbatch", ...])`; `run_hpc.py:169 check_job_status` → real `squeue` polling.
- `src/config.py:9 max_loop: int = 25` controls both the error-recovery cap in `hpc_runner_node.py:45` and the reviewer cap in `router_func.py:155-159`.
- FoamBench has 110 tasks → embarrassingly parallel benchmark workload (referenced in paper [arXiv 2509.20374](https://arxiv.org/abs/2509.20374); cases live in FoamBench dataset, not in this repo).
- OpenFOAM itself is MPI-parallel inside each case.
- Multi-LLM backend: `src/config.py:32 model_provider` supports `openai` / `openai-codex` / `ollama` / `bedrock` / `anthropic`.

### Caveat — LLM-generated SLURM scripts (non-determinism)

The SLURM submission script is **not** a deterministic template — it's generated by the LLM each run (`run_hpc.py:11-68 create_slurm_script`, with `system_prompt` "You are an expert in HPC cluster job submission and SLURM scripting…"). On retry, `create_slurm_script_with_error_context` (line 73) feeds the prior script + error message back to the LLM for self-repair. Cluster-info extraction is also LLM-driven (`run_hpc.py:200 extract_cluster_info_from_requirement`), with fallback defaults at lines 277-280 (`default_account` / `normal` / 1 node / 1 task).

- **Pro:** LLM can adapt to PNNL-specific quirks (Slingshot interconnect, module-load conventions, OpenFOAM build paths) without code changes.
- **Con:** non-deterministic. Two runs with identical `cluster_info` may emit different `submit_job.slurm` files. For reproducible deploys, cache the first successful script and reuse it (a one-line config knob would address this).
- **Workaround for Deception:** put cluster details verbatim in `user_requirement.txt` (e.g., "Use SLURM partition `shared` with account `my_account`, 4 nodes, 32 tasks/node"), so the extractor has unambiguous input.

### HPC/cloud feasibility
Already targets SLURM-style HPC explicitly (`run_hpc.py`). Cloud LLM calls + Deception SLURM CFD jobs is the canonical hybrid pattern. The MCP server hooks make multi-cluster deployment plausible — different clients could target different clusters by configuring `cluster_info` per-invocation.

### Candidate-set role
Adds a **CFD agentic workflow with native SLURM submission** — distinct domain (no prior coverage), distinct DAG (review-retry loop on MPI compute), and the strongest out-of-the-box hybrid HPC/cloud story of any candidate. The 6-tool MCP interface also makes Foam-Agent the cleanest example of an **agentic scientific workflow exposed as external per-stage tools**, which is exactly the substrate pattern the PI's review pushes toward.

### Improvement opportunities
- **Deterministic SLURM fallback.** A small PR adding `slurm_template_path: Optional[str]` to `cluster_info` (skip the LLM if a template is provided) would address the reproducibility concern.
- The 25-iter reviewer loop is a natural locality target (cache solver outputs across iterations).
- Cross-case parallelism (FoamBench 110 tasks) maps cleanly to SLURM array jobs.
- The HPC-Runner node could itself become tunable across multiple clusters (different `cluster_info` per case → multi-cluster bursting).

---

## SimAgents

### Material
- Paper: [arXiv 2507.08958](https://arxiv.org/abs/2507.08958), July 2025. Zhang et al.
- Code: [github.com/xwzhang98/SimAgents](https://github.com/xwzhang98/SimAgents) — last commit 2025-07-09.

### Overview
Multi-agent system that extracts cosmological-simulation parameters from papers via RAG, validates against MP-Gadget software constraints, generates executable configs + visualization code, and submits MP-Gadget runs to SLURM.

### Selection fit
**Strong candidate** — best fit on the "easy to scale" criterion since SLURM submission is first-class (`utils/slurm_utils.py:submit_slurm_job`). Mixed bottleneck profile (paper RAG IO + MP-Gadget MPI compute + LLM agent planning) closely matches what the PI wants to study.

### Agents
- `PhysicsAgent` — RAG over paper PDFs to extract simulation parameters.
- `SoftwareAgent` — validates parameters against MP-Gadget documentation / hard constraints.
- `ParameterRetriever` — queries the simulation parameter database.
- `VisualizationAgent` — produces analysis scripts.
- `DensityFieldAgent` — analyzes density fields from MP-Gadget output.
- `CodeExecutor` — runs LLM-generated analysis code.

### Data-intensive tasks
MP-Gadget cosmological simulation outputs (snapshot files, halo catalogs) are TB-scale for production runs; paper-RAG IO is light.

### Inference-intensive tasks
- **Pattern (a)** — none inside SimAgents; analysis is post-processing.
- **Pattern (b)** — RAG + multi-agent planning produces tens to hundreds of LLM calls per simulation campaign.

### Compute-intensive tasks
MP-Gadget itself (MPI-parallel N-body cosmological simulator) is the dominant compute, hours-to-days per box.

### DAG pattern
Linear with conditional fan-out:
Paper → ParameterExtraction (PhysicsAgent + SoftwareAgent) → Visualization/DensityField workflows → SLURM submission → post-analysis.

### Orchestration readiness
Strong. Workflows in `workflows/{parameter_extraction,visualization_workflow,density_field_workflow,complete_visualization_workflow}.py` — discrete stages with clear boundaries. Each workflow can be invoked independently.

### Scaling knobs
- **Native SLURM submission** (`utils/slurm_utils.py:submit_slurm_job`) — direct entry into HPC scheduling.
- MP-Gadget itself MPI-parallel; box size + particle count are direct input-size knobs.
- Paper-extraction batchable across multiple papers.

### HPC/cloud feasibility
Already SLURM-aware. Cloud LLM + Deception MP-Gadget is the natural hybrid placement. Paper RAG can use a local vector store (no internet round-trip required).

### Candidate-set role
Adds a **cosmological-simulation agentic workflow with native SLURM hooks** — Montage-adjacent (different scientific question, similar HPC profile), and the only candidate to surface with `submit_slurm_job` already exposed as a utility.

### Improvement opportunities
- Caching: paper-extraction results across simulations could amortize RAG cost.
- Parameter sensitivity sweeps map cleanly to SLURM array jobs (one job per parameter combination).
- The CodeExecutor stage could be sandboxed for safer multi-tenant deployment.

---

# Tier B — Strong runners-up

These satisfy 4 of 5 criteria or have one specific gap. Listed alphabetically; one-paragraph each.

## Agentomics-ML
[github.com/BioGeMT/agentomics-ml](https://github.com/BioGeMT/agentomics-ml) — ISMB 2026, [arXiv 2506.05542](https://arxiv.org/abs/2506.05542). Autonomous agent that develops supervised biomedical ML models for genomic/transcriptomic CSV datasets. **Fully CLI-orchestrated**: `run.sh` wraps `scripts/{orchestrator,train,inference,build}.sh`; Docker/Conda + GPU-aware (`--gpus all`). Knobs: `--model`, `--dataset`, `--iterations`, `--timeout`, `--spend-limit`, `--cpu-only`. The `orchestrator.sh` already enumerates (REPETITIONS × DATASETS × MODELS) — drop-in for `sbatch --array`. **Gap**: parallelism is across runs, not within one agent trajectory (the LLM loop is serial inside a run).

## AutoLabs (PNNL)
[github.com/pnnl/AutoLabs](https://github.com/pnnl/AutoLabs) — [arXiv 2509.25651](https://arxiv.org/abs/2509.25651), 2025. **PNNL-internal**, last push 2026-04-01, 3 GitHub stars. Originally framed as "cognitive multi-agent system for autonomous chemical synthesis"; **corrected May 2026 after repo audit** to: **Streamlit-based LLM experiment-planner that emits LSR (Lab Step Representation) XML files for a separate (proprietary, not-in-repo) robotic platform**. LangGraph `StateGraph` with supervisor + 6 active nodes (Understand_And_Refine, Calculate_Chemical_Amounts, Determine_Vial_Organization, Determine_Processing_Steps, Generate_Final_Steps, optional Self_Checks) — verified at `graph.py:62-94`; note 2 of 8 paper-described nodes are commented-out in the active build path. F1>0.89 measures human-judged plan correctness, not scientific output (no DFT/MD/ML inference in the repo).

**Multiple gaps for HPC deployment:**
- **Streamlit-only entry.** `streamlit run app.py` per README.md:47; verified no `argparse` in any Python file; LangGraph builds against `st.session_state["memory"]` checkpointer at `graph.py:106`. Cannot run headlessly without ~hundreds of LOC refactor to decouple from Streamlit.
- **No compute kernel** — repo is 100% LLM calls + Streamlit UI. No simulator, no batched inference, no HPC-relevant computation. The "robotic side" is a separate downstream system that consumes the emitted LSR XML; AutoLabs the repo does not control the robot.
- **No SLURM hooks anywhere** (verified `grep -rnE "Slurm|slurm|sbatch"` returns zero).
- **No subprocess execution shipped** — `app.py:309-312` subprocess calls are all commented out.
- **No scaling axes apply** — single-chat-session LLM planning that runs anywhere; placing it on Deception adds nothing.

**Status:** retained on the ranking table at #6 on PNNL-provenance bonus only (deployment friction on Deception is the controlling factor for a PoC; PNNL repos still get priority access). Strict reading of the 4-criterion rubric would drop AutoLabs much lower or to the drop list. ChemReasoner is the genuinely-PoC-viable PNNL candidate.

## AtomAgents
[github.com/lamm-mit/AtomAgents](https://github.com/lamm-mit/AtomAgents) — PNAS 122(4):e2414074122 (2025), MIT Buehler lab. Multi-agent AutoGen system for alloy design via LAMMPS (lattice constants, elastic constants, surface energies, screw-dislocation Peierls barriers via NEB). Real multi-agent: AutoGen `GroupChat` with `scientist`, `engineer_core`, `admin_core`, `coder_user`, planning sub-group, RAG sub-group. **Gap**: core is one monolithic `AtomAgents.py` (3015 lines) with notebook drivers — agent-tools (each LAMMPS call) are modular but the orchestration is concentrated in one file. Per-tool calls already use `subprocess` to LAMMPS; refactor to extract sub-routines is medium-cost.

## CMBAgent / Denario
[github.com/CMBAgents/cmbagent](https://github.com/CMBAgents/cmbagent) ([arXiv 2507.07257](https://arxiv.org/abs/2507.07257)) + [github.com/AstroPilot-AI/Denario](https://github.com/AstroPilot-AI/Denario) ([arXiv 2510.26887](https://arxiv.org/abs/2510.26887)). ~30-LLM-agent "Planning & Control" system for end-to-end cosmology analyses (supernova H0, CMB, gravitational-wave GW231123). Built on AG2 + LangGraph. Won NeurIPS 2025 Fair Universe. Modular agent folder layout (`cmbagent/agents/{admin,coding,control,hypothesis,planning,research,specialized}`) and workflow folder (`cmbagent/workflows/`). **Gap**: 30-agent footprint is large; orchestration story is more about agent-coordination than per-stage SLURM scheduling.

## ClimSight
[github.com/CliDyn/climsight](https://github.com/CliDyn/climsight) — [Nature *npj Climate Action* 2025](https://www.nature.com/articles/s44168-025-00300-y). Localized climate-impact analysis: LangGraph sub-graph filters/plans, downloads ERA5/DestinE/CMIP6 in parallel via `ThreadPoolExecutor`, runs sandboxed Python analysis, generates report. RAG over IPCC reports. **Direct PyFLEXTRKR-analog**: climate post-processing with mixed IO+LLM bottleneck. **Gap**: no native SLURM submission (Docker only); ~12 GB DestinE dataset is the input-size knob.

## DynaMate (Schwaller, EPFL — protein-ligand MD)
[github.com/schwallergroup/DynaMate](https://github.com/schwallergroup/DynaMate) — [arXiv 2512.10034](https://arxiv.org/abs/2512.10034). Two-stage agent (PrepAgent → MDAgent) for autonomous protein-ligand MD via GROMACS/AMBER. **Pipeline stages are literal shell scripts** in `src/scripts/`: `run_tleap.sh`, `solvate_Gromacs_ff14sb.sh`, `equil_Gromacs.sh`, `prod_Gromacs.sh`, `analysis_Gromacs.sh` + `.mdp` configs. GROMACS native MPI/GPU parallelism; binding-affinity (MM/PB(GB)SA) post-processing. DeepDriveMD-analog with cleaner orchestration. Very active (commits as recent as 2026-05-11).

## DynaMate (Mendible — LAMMPS materials MD)
[github.com/omendibleba/DynaMate](https://github.com/omendibleba/DynaMate) — *RSC Mol Syst Des Eng* D5ME00062A (2025). **Different project, same name.** 5 specialized agents in `agent_1/` … `agent_5/` directories each with `A{i}_tool_*.py` modules; LAMMPS-driven materials MD. Cleanest explicit modularity in the survey (one directory per agent). **Gap**: smaller community than the Schwaller variant.

## Earth-Agent
[github.com/opendatalab/Earth-Agent](https://github.com/opendatalab/Earth-Agent) — [arXiv 2509.23141](https://arxiv.org/abs/2509.23141), ICLR 2026. Single ReAct agent dispatching across 104 EO tools for satellite-imagery analysis (RGB + spectral). Earth-Bench has 248 tasks × 13,729 images — embarrassingly parallel. Distinct DAG = fan-out tool-calls over many images. **Gap**: single-agent ReAct, not multi-agent; tool-call overhead dominates for small queries.

## LLM4HEP
[huggingface.co/HWresearch/LLM4HEP](https://huggingface.co/HWresearch/LLM4HEP) — [arXiv 2512.07785](https://arxiv.org/abs/2512.07785), NeurIPS ML4PS 2025. Supervisor-coder LLM agent + **Snakemake** for the Higgs diphoton cross-section measurement on ATLAS Open Data: 5-stage pipeline (ROOT inspection → ntuple conversion → preprocessing → S/B separation with TabPFN → categorization). Benchmarked across Gemini 2.5 / GPT-5 / Claude / Qwen-3 / gpt-oss-120b. **The Snakemake foundation natively supports SLURM**; 5 separate stages with file-based provenance. **Gap**: code is on Hugging Face, not GitHub — quirkier hosting for the engine code.

## SciToolAgent
[github.com/HICAI-ZJU/SciToolAgent](https://github.com/HICAI-ZJU/SciToolAgent) — [*Nature Computational Science* 2025](https://www.nature.com/articles/s43588-025-00849-y), [arXiv 2507.20280](https://arxiv.org/abs/2507.20280). Cross-domain (biology + chemistry + materials), KG-orchestrated. 500+ scientific tool registry with Planner / Executor / Summarizer LLMs and a SciToolKG (scientific-tool knowledge graph). Clean directory split: `ToolsAgent/`, `KG/`, `SciToolEval/`, `scripts/generate_kg_index.py`. **Gap**: KG-driven planning is unusual; would require new scheduler primitives to optimize over the tool graph.

## StarWhisper Telescope (NGSS)
[github.com/Yu-Yang-Li/StarWhisper](https://github.com/Yu-Yang-Li/StarWhisper) (NGSS subfolder) — [arXiv 2412.06412](https://arxiv.org/abs/2412.06412), [*Nature Communications Engineering* 2025](https://www.nature.com/articles/s44172-025-00520-4). 317 stars, Apache-2.0. n8n-based agent graph driving real time-domain astronomy: nightly observation planning, NINA telescope control, difference-imaging pipeline (HOTPANTS / Scamp / SWarp / astrometry.net), TNS transient reporting. 10 telescopes today, blueprint for 60-telescope GOTTA array. **Closest agentic Montage-analog** — strong before/after story against the PI's prior Montage experience. **Gap**: n8n is an unusual orchestration substrate (visual workflow JSON); image-processing chain is external (X-OPSTEP).

---

# Tier C — Partial fits / niche

Worth knowing about, lower priority than Tier B:

- **Biomni / A1** ([github.com/snap-stanford/Biomni](https://github.com/snap-stanford/Biomni), 3.1k stars) — General-purpose biomedical agent over 24 sub-domains via LangGraph + tool registry. Strong domain coverage but single REPL: stages are buried in `run_python_repl`. Hard to map to per-stage SLURM.
- **STELLA** ([github.com/zaixizhang/STELLA](https://github.com/zaixizhang/STELLA)) — Self-evolving multi-agent for biomedical research (Manager/Dev/Critic/Tool-Creation); benchmarked on Humanity's Last Exam. Single `stella_core.py` entrypoint.
- **MDCrow** ([github.com/ur-whitelab/MDCrow](https://github.com/ur-whitelab/MDCrow), 238 stars) — LangChain ReAct agent over OpenMM with ~40 tools. Closer to ChemCrow in shape than to a staged workflow.
- **Robin** ([github.com/Future-House/robin](https://github.com/Future-House/robin)) — FutureHouse multi-agent drug-discovery loop with explicit `Step` objects and `parallel: int` knobs. Clean stage abstraction, but the **compute-heavy data-analysis step calls FutureHouse's hosted Edison SaaS** (paid credits). Disqualifies for an HPC-only PoC unless we replace the executor.
- **PolyJarvis** ([github.com/arz-2/PolyJarvis](https://github.com/arz-2/PolyJarvis)) — Polymer MD via RadonPy + LAMMPS, MCP-server architecture (local + remote GPU). Cleanest distributed split in the survey, but only 4 stars and small community.
- **ClimAgent** ([arXiv 2604.16922](https://arxiv.org/abs/2604.16922), HKUST) — Closest PyFLEXTRKR-analog: typhoon trajectories, atmospheric forcing, weather forecasting. 150 specialized tools + 30 databases. **Gap**: GitHub URL stated in paper but clone failed anonymously — verify code access before committing.
- **Agents of Discovery** ([github.com/uhh-pd-ml/AgentsOfDiscovery](https://github.com/uhh-pd-ml/AgentsOfDiscovery), Sep 2025) — Multi-role LLM-agent (researcher + coder + logic-reviewer) for LHC anomaly detection. Singularity-friendly. Redundant with LLM4HEP for HEP coverage; pick one.
- **MDAgent2** ([github.com/FredericVAN/PKU_MDAgent2](https://github.com/FredericVAN/PKU_MDAgent2), [arXiv 2601.02075](https://arxiv.org/abs/2601.02075)) — Multi-agent LAMMPS materials MD (LangGraph + AutoGen backends). 26k-line monolithic state-graph file blocks per-stage orchestration.
- **MooseAgent** ([github.com/taozhan18/MooseAgent](https://github.com/taozhan18/MooseAgent)) — Reactor / multiphysics input-card generator for MOOSE. Small repo (~14 stars), unique multiphysics angle.
- **IAN** ([github.com/NIH-NEI/IAN](https://github.com/NIH-NEI/IAN)) — Multi-omics enrichment analysis (WikiPathways, KEGG, Reactome). R package with multi-agent prompts; Docker shipped. Limited scaling knobs.

---

# Drop list

Code unavailable, repo is a stub, or doesn't meet the criteria after deeper inspection:

- **Coscientist** ([github.com/gomesgroup/coscientist](https://github.com/gomesgroup/coscientist)) — Public repo is supporting-info data + a 110-line reference loop. The agent that ran the *Nature* 2023 cloud-lab experiments was not released. Famous paper, unusable code.
- **CRISPR-GPT** ([github.com/cong-lab/crispr-gpt-pub](https://github.com/cong-lab/crispr-gpt-pub)) — Public repo is a Gradio chat front-end only; README explicitly states full code is withheld pending US AI regulations. "Light version" only.
- **HoneyComb** ([arXiv 2409.00135](https://arxiv.org/abs/2409.00135), EMNLP Findings 2024) — Paper claims "open-source system" but no public GitHub repo locatable.
- **Mephisto** ([arXiv 2510.08354](https://arxiv.org/abs/2510.08354)) — JWST galaxy SED-fitting multi-agent. Paper-stage, no public code yet. Revisit in 6 months.
- **MetaOpenFOAM** ([github.com/Terry-cyx/MetaOpenFOAM](https://github.com/Terry-cyx/MetaOpenFOAM)) — Earlier MetaGPT-based CFD agent, deprecated and superseded by Foam-Agent. Mention only for completeness.
- **MatAgent** ([github.com/adibgpt/MatAgent](https://github.com/adibgpt/MatAgent)) — Six independent toy notebooks rather than a unified workflow; not a runnable scientific pipeline.
- **TxAgent** ([github.com/mims-harvard/TxAgent](https://github.com/mims-harvard/TxAgent)) — Drug-interaction Q/A agent. Single `agent.run_multistep_agent(question)` call; no pipeline stages.
- **Aviary / ScienceAgentBench / OctoTools** — Benchmarks or generic agent frameworks, not scientific workflows. Useful context, not candidates.

---

# Domain coverage map

How the new candidates align with the PI's prior workflow domains:

| PI prior workflow | Direct agentic analog (new candidates) | Notes |
|---|---|---|
| 1000 Genomes (bioinformatics) | **BioMaster**, Agentomics-ML, Biomni | BioMaster is closest in shape (LLM-emitted bash pipeline). |
| Montage (astronomy mosaicking) | **StarWhisper/NGSS**, SimAgents, CMBAgent/Denario | StarWhisper is the cleanest "before/after" parallel — same time-domain optical astronomy domain. |
| PyFLEXTRKR (weather feature tracking) | **ClimSight**, ClimAgent (code-access TBC), Earth-Agent | ClimSight is the strongest with public code; ClimAgent is the typhoon-tracking closest match if code is accessible. |
| DeepDriveMD (molecular dynamics) | **DynaMate-Schwaller** (protein-ligand), DynaMate-Mendible (LAMMPS), AtomAgents, MDCrow | DynaMate-Schwaller closest in scientific intent. |
| SRA Search (bioinformatics) | Covered by existing GenoMAS + BioMaster | — |

Two **PNNL-internal** repos surfaced (`pnnl/chemreasoner` + `pnnl/AutoLabs`) — both are direct contributions from PNNL groups, which makes Deception deployment political/practical paths shortest.

---

# Barren sub-domains (searched, found nothing meeting all 5 criteria)

These domains do not currently host any agentic scientific workflow meeting the PI's criteria as of May 2026:

- **Plasma physics / fusion** (DIII-D, ITER, JET, MAST-U) — RL/ML for tokamak control exists, but no LLM-agent workflows.
- **Numerical relativity** — ML surrogates for waveforms exist; no LLM-agent orchestration paper.
- **LIGO/Virgo online GW pipelines** — Single-model classifiers exist; no full agentic workflow. The Denario GW231123 example is the only agentic GW analysis found.
- **SKA radio astronomy** — nothing agentic.
- **Hydrology** (ParFlow / MODFLOW) — only the simulators, no agent layer.
- **Seismic / subsurface CO₂** — ML-for-reservoir-sim exists; no LLM-agent.
- **E3SM / CESM agent wrappers** — no DOE-affiliated announcement located. (PNNL hosts E3SM development; this could be a PoC contribution direction.)

User should not waste effort searching these again until late 2026.

---

# Recommended next steps

1. **Validate the Tier A repos hands-on**: clone, build, run the canonical end-to-end example on a Deception login node. Priorities in order: **ChemReasoner** (PNNL, fastest political path) → **Foam-Agent** (test the native SLURM submission against Deception's queue) → **BioMaster** (intercept `subprocess.run(["bash", X])` and rewrite to `sbatch`) → **SimAgents** (test `submit_slurm_job`).
2. **Decide on the diversity story**: the four Tier A candidates span chemistry / biology / engineering / astronomy and four distinct DAG shapes (tree search / linear with debug-loop / iterative refinement / SLURM-driven post-processing). If the PI wants tighter parity with prior workflows, swap SimAgents for StarWhisper (Montage analog) or ClimSight (PyFLEXTRKR analog).
3. **Resolve the DynaMate ambiguity**: two unrelated projects share the name. Clarify with the PI which scientific intent (protein-ligand MD or LAMMPS materials MD) is preferred before listing one as a candidate.
4. **Re-evaluate the candidate ranking in `candidate_workflows_claude_order.v2.md`**: the new Tier A candidates likely outrank GenoMAS, DP-GEN, AI Scientist v2, and possibly SciLink on the strict orchestrability+scalability axes. Worth a follow-up reshuffle once the PI weighs in.
5. **Pursue the empty domains as PoC contributions**: an E3SM + LLM-agent wrapper (or any of the listed barren sub-domains) would be a genuine research contribution since no existing workflow occupies that niche.
