# Orchestration-Readiness Audit for Top Workflow Repos

Live repo check date: May 11, 2026 (revision 2 — see "Revision 2 log")

This audit checks whether the top shortlisted agentic scientific workflows are not only agentic and dynamic, but also externally orchestratable. The practical question is: can we write Slurm/cloud orchestration around the workflow using existing scripts, CLI commands, workflow files, or documented stage boundaries, without reverse-engineering one large main function?

SRAgent/scBaseCount is intentionally skipped because the review comments state that a colleague is already working on it.

## Readiness Rubric

- **Excellent**: native workflow/HPC/cloud backend or generated workflow files.
- **Strong**: modular stage scripts/APIs and examples, with limited Slurm wrapping needed.
- **Moderate**: runnable but mostly through one launcher/orchestrator.
- **Weak/Unclear**: code missing, repo unclear, or no externally orchestratable stage boundaries.

## Revision 2 log

This revision (May 11, 2026) was triggered by the PI's two new selection-criteria gates (`Notes/review_comments_1.md`): (1) skip SRAgent — colleague is on it; (2) workflow stages must be modularized into separate scripts/programs so we can write SLURM/cloud orchestration on top. Six candidates were re-audited against the orchestrability gate with concrete code-path evidence. Deltas per candidate:

- **SciLink** — Strong (confirmed and sharpened). Real CLI subcommands per stage: `scilink/cli/{plan,analyze,simulate,prepare_ff,serve,ui}.py`. DFT dispatch path is genuine: file generation via `VaspInputAgent.generate_vasp_inputs()` (`scilink/agents/sim_agents/vasp_agent.py:213`) or rule-based `Atomate2Input.generate()` (`scilink/agents/sim_agents/atomate2_utils.py:22`), submission via `submit_vasp_job()` (`scilink/agents/sim_agents/simulation_orchestrator_tools.py:1201-1304`) and a clean scheduler abstraction at `scilink/hpc/scheduler.py` (504 lines, SLURM/PBS/LSF with `SlurmScheduler.submit()` running `sbatch` at line 148). Auto-detection via `command -v squeue/qsub/bsub` in `scilink/hpc/probe.py`. Ships Dockerfiles and `examples/vasp/benchmark_suite.py` which emits per-case SLURM scripts + `submit_all.sh`. **Scaling knobs**: `scilink/hpc/scheduler.py:52-56` exposes per-job `partition`/`nodes`/`ntasks`/`time_limit`; `examples/vasp/benchmark_suite.py` has a `BenchmarkCase` dataclass carrying per-case `walltime`/`nodes`/`ntasks_per_node` (default 16) baked into the generated `#SBATCH` header; chunked tool dispatch in `scilink/cli/simulate.py:306-307` (chunks of 6). Trade-off: no global concurrent-SLURM-job cap — workflow-wide parallelism comes from case count + cluster queue limits.

- **FlowAgent** — Excellent (confirmed and sharpened). Real executors in `flowagent/core/executors.py`: LocalExecutor (line 81), CGATExecutor (line 144 — cgat-core/DRMAA), HPCExecutor (line 257 — SLURM via cgatcore at line 272, SGE/TORQUE via raw `drmaa.Session()` at line 276), KubernetesExecutor (line 417 — `k8s_client.BatchV1Api`), plus raw `sbatch` shell submission in `flowagent/core/executor.py:193-222`. Nextflow/Snakemake delegating wrappers in `flowagent/core/executor_factory.py:25,82`. Genuine LLM agents in `flowagent/agents/llm_agent.py:16` (`LLMAgent.plan_execution` line 69, `handle_error` line 90, `generate_command` line 112) and `flowagent/core/agent_loop.py:224 run_agent_loop` using `provider.chat_with_tools(messages, AGENT_TOOLS)` (line 290). Bundled domain workflows in `flowagent/presets/catalog.py`: rnaseq-kallisto, rnaseq-star, chipseq. **Scaling knobs**: `flowagent/config/settings.py:77-86` exposes tunable defaults — `HPC_SYSTEM`, `HPC_QUEUE`, `HPC_DEFAULT_MEMORY` (`"4G"`), `HPC_DEFAULT_CPUS` (`1`), `HPC_DEFAULT_TIME` (`60`min), plus SLURM-specific equivalents (`SLURM_QUEUE`, `SLURM_DEFAULT_MEMORY`, `SLURM_DEFAULT_CPUS`) and a `DEFAULT_WORKFLOW_PARAMS` dict. Per-stage resource override via `resources.get("memory"/"cpus"/"queue"/"time_min", ...)` in `executors.py:178-181, 306-309` — the LLM-emitted plan can carry per-step requirements. Backend itself selectable via `EXECUTOR_TYPE` env var (local/slurm/cgat/hpc/kubernetes/nextflow/snakemake).

- **DP-GEN** — Sharpen (downgrade on modularity gate). Active-learning loop is a single Python `while` in one process: `dpgen/generator/run.py:4966 run_iter(param_file, machine_file)` iterates and dispatches 9 sub-stages (`make_train`, `run_train`, `post_train`, `make_model_devi`, `run_model_devi`, `post_model_devi`, `make_fp`, `run_fp`, `post_fp`) as **in-process function calls** via an `if jj == N` ladder (lines 5028-5063). They are not exposed as CLI subcommands; the only subcommands in `dpgen/main.py` are `init_surf|init_bulk|init_reaction|run|run/report|collect|simplify|autotest|db|gui` — there is no `dpgen train`, `dpgen explore`, `dpgen label`. Only `autotest` exposes `make|run|post` phases (`main.py:190`). No Snakefile/Nextflow/standalone batch scripts. `dpdispatcher` `machine.json` examples (`examples/machine/DeePMD-kit-1.x/machine-slurm-qe.json`, `machine-lsf-slurm-cp2k.json`, `machine-pbs-gaussian.json`) configure SBATCH from within the Python process.

- **GenoMAS** — Sharpen (add refactor estimate). Single asyncio process: `main.py:15-174` is the only top-level entrypoint, building an `Environment` (`environment.py:17`) holding all 6 agents and calling `await env.run(...)` (`main.py:170`). `Environment.run` (`environment.py:221-387`) drives all stages — for every `(trait, condition)` it sequentially calls `run_task(Role.GEO_AGENT)`, `run_task(Role.TCGA_AGENT)`, then `run_task(Role.STATISTICIAN_AGENT)` (lines 332, 348, 366). Agents communicate via in-memory `self.message_queue` (line 37) routed by `core/messaging.py` types. No CLI per agent, no Snakefile, no SLURM/PBS examples, no Dockerfile. Per-cohort isolation (`run_task_isolated`, `_preprocess_single_cohort` at lines 152-219) is the favorable refactor seam. Refactor estimate to externalize stages into SLURM-submittable units: ~1-2 weeks (a few hundred LOC of orchestration shim + a stage-state schema for serializing PI/CodeReviewer/DomainExpert message state across job boundaries).

- **AI Scientist v2** — No change. Existing audit_1 verdict (Moderate) stands; no new evidence required.

- **AMLP** — Verdict overwrite (Unclear → Weak). Repository is identified as **`adamlaho/AMLP`** (cited in arXiv 2509.21647 data-availability). Two monolithic entry scripts: `amlpt.py` (5600+ lines — multi-agent + input/output generation) and `amlpa.py` (analysis/MD). Stage selection via an interactive menu (README:120, "five operation modes"). No orchestration shipped: one unrelated `example/generate_potcar.sh`; sole SLURM mention is a commented hint string in `amlpt.py:5616`. Canonical command: `python3 amlpt.py` (README:117). Reclassify as **Weak** with explicit repo, not "Unclear".

- **cryoAgent and HyperFlow** — Two new candidates audited in this revision. See `### 7. cryoAgent` and `### 8. HyperFlow / 1000genome-workflow-composer` below.

## Summary Ranking

| Rank | Candidate                                                                                                                        | Readiness                                                                                            | Best role                                       | Main evidence                                                                                                                                                                                                                                                                                                                                                                               | Main caveat                                                                                                                                                                                                                                                                 |
| ---- | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | [FlowAgent](https://github.com/EnteloBio/flowagent)                                                                              | **Excellent**                                                                                        | Orchestration substrate or harness              | Native executor options include local, SLURM, cgat, HPC, Kubernetes, Nextflow, and Snakemake; can emit Nextflow/Snakemake; includes checkpoint/resume, presets, and benchmark coverage.                                                                                                                                                                                                     | It is more of a workflow generator/orchestrator than a single scientific workload with heavy internal inference.                                                                                                                                                            |
| 2    | [SciLink](https://github.com/ziatdinovmax/SciLink)                                                                               | **Strong**                                                                                           | Best scientific target for deeper audit         | Planning, analysis, and simulation agents; CLI/Python APIs; checkpointed outputs; VASP example scripts; per-case SLURM script generation for VASP examples.                                                                                                                                                                                                                                 | It still needs a site-specific mapping from generated simulation inputs to the actual Deception Slurm/VASP environment.                                                                                                                                                     |
| 3    | [DP-GEN](https://github.com/deepmodeling/dpgen)                                                                                  | **Excellent HPC dispatcher, but AL loop is one in-process while-loop**                               | HPC dispatcher fallback only                    | `dpdispatcher` natively supports Slurm/PBS/LSF/cloud via `machine.json`; canonical `dpgen run`, `init`, `simplify`, and `autotest` workflows.                                                                                                                                                                                                                                               | AL loop in `dpgen/generator/run.py:4966 run_iter()` dispatches 9 sub-stages as in-process function calls; orchestrable only as a single `dpgen run` invocation. Core is non-agentic.                                                                                        |
| 4    | [GenoMAS](https://github.com/Liu-Hy/GenoMAS)                                                                                     | **Moderate**                                                                                         | Agentic-dynamic baseline                        | Clear setup, data validation/download helpers, `main.py` runs, Action Units, parallel cohort mode, quick-test, and checkpoint resume.                                                                                                                                                                                                                                                       | No native Slurm/workflow-engine interface; most execution is driven through one main launcher.                                                                                                                                                                              |
| 5    | [AI Scientist v2](https://github.com/SakanaAI/AI-Scientist-v2)                                                                   | **Moderate**                                                                                         | Dynamic tree-search benchmark                   | `bfts_config.yaml`, `launch_scientist_bfts.py`, configurable `num_workers`, experiment logs, and tree visualization.                                                                                                                                                                                                                                                                        | No scheduler backend, workflow-engine files, or cluster-native staging for per-node jobs.                                                                                                                                                                                   |
| 6    | [AMLP](https://github.com/adamlaho/AMLP) / LLM-assisted MLIP wrapper                                                             | **Weak — repo found, but monolithic**                                                                | Do not pursue                                   | Repo identified (`adamlaho/AMLP`, cited in arXiv 2509.21647 data-availability); LLM agents for electronic-structure code selection, input preparation, output conversion, and MACE training/validation.                                                                                                                                                                                     | Two monolithic entry scripts (`amlpt.py` 5600+ lines, `amlpa.py`); interactive-menu stage selection; no orchestration shipped (sole SLURM mention is a commented hint string at `amlpt.py:5616`).                                                                           |
| 7    | cryoAgent (Li, Yang, Xiao, Niu, Y. Zhang, Y. Zhu, F. Sun — bioRxiv 2026-04-20)                                                   | **Drop — no public code anywhere**                                                                   | —                                               | Paper describes LLM-driven agentic cryo-EM image processing (tool-use + reflection over RELION/CTFFIND/cryoSPARC + Cryo-IEF embeddings + 10⁶+ per-particle CNN inference).                                                                                                                                                                                                                  | Exhausted GitHub/Bing/Google Scholar/ORCID/OpenAlex/Crossref/Semantic Scholar/Europe PMC/Fei Sun lab page/first-author GitHub `smallelephant9516` — no repo found; the two `Jing0715-fer/cryoagent*` repos are unrelated personal Flask+Claude apps. Revisit in 3-6 months. |
| 8    | [HyperFlow / Workflow Composer](https://github.com/hyperflow-wms/1000genome-workflow) (Balis et al., arXiv:2604.21910, Apr 2026) | **Mixed — agents only in 2026 companion `workflow-composer`; backends K8s/Fargate/Lambda; no SLURM** | Emerging candidate; needs SLURM backend written | JSON workflow spec where each `process` is a separate OS executable; Composer (LiteLLM + Instructor + Pydantic, Gemini 2.0 Flash) emits `workflow.json` from natural-language research questions; four agent roles (Conductor / Workflow Composer / Deployment Service / Execution Sentinel); engine backends in `hyperflow/functions/`: K8s, AWS Fargate/Lambda, AMQP, Redis, REST, local. | `grep -ri slurm` returns nothing — no SLURM backend. LLM controls parameters and which DAG to compose, not DAG topology at runtime. Demo workflow is 1000 Genomes — same one the PI's group has prior static-pipeline experience with.                                      |

## Candidate Notes

### 1. FlowAgent

Source checked: [FlowAgent README](https://github.com/EnteloBio/flowagent)

**Stage/module boundaries found**

- Natural-language prompt is converted into a structured workflow plan.
- The repo exposes planner, executor, workflow DAG/state/manager, pipeline generator, smart resume, reports, presets, and custom-script mechanisms.
- It has documented workflow presets for bioinformatics templates and a custom-script contract using `metadata.json`.

**Orchestration interface found**

- CLI: `flowagent prompt "<natural language>"`.
- Pipeline formats: shell, Nextflow, and Snakemake.
- Executors: local, SLURM, cgat, HPC, Kubernetes, Nextflow, and Snakemake.
- Nextflow and Snakemake generation can emit `main.nf` / `nextflow.config` or `Snakefile` / `config.yaml`.
- HPC notes document `EXECUTOR_TYPE`, `HPC_SYSTEM`, `HPC_QUEUE`, and cluster defaults.
- Benchmarks include executor coverage and generated pipeline fidelity.

**Missing pieces**

- The scientific workload is delegated to the generated or preset pipeline; FlowAgent itself is not the main data/inference/compute-heavy scientific workflow.
- The agentic core is useful for planning and recovery, but less scientifically rich than SciLink or GenoMAS.

**Slurm/cloud wrapper feasibility**

Excellent. FlowAgent already targets Slurm-style and cloud/container-style backends. It could serve as a harness for testing how an agent-generated workflow maps to local, Slurm, Kubernetes, Nextflow, or Snakemake execution.

**Recommendation**

Use FlowAgent as the orchestration reference and possible harness, not necessarily the final scientific workload. It is the clearest example of the interface style we want.

### 2. SciLink

Source checked: [SciLink README](https://github.com/ziatdinovmax/SciLink)

**Stage/module boundaries found**

- Three major agent systems: planning agents, experimental analysis agents, and simulation agents.
- Planning agents include a planning orchestrator, planning agent, scalarizer, Bayesian optimization agent, RAG/knowledge components, and literature-aware planning.
- Analysis agents include multimodal data analysis for images, spectra, hyperspectral datacubes, curve fitting, and claim generation.
- Simulation agents include DFT/VASP orchestration, VASP input recovery, quality assessment, LAMMPS agents, and structure/force-field agents.

**Orchestration interface found**

- CLI: `scilink plan`, `scilink analyze`, `scilink serve`, and related options.
- Python APIs for planning, analysis, optimization, DFT input generation, quality checks, and failure recovery.
- Output structure includes `plan.json`, `plan.html`, `checkpoint.json`, `output_scripts/`, analysis results, visualizations, and reports.
- VASP example scripts are present under `examples/vasp/`, including an end-to-end pipeline, benchmark suite, failure harness, and per-case SLURM script generation for VASP examples.
- Dockerfile and simulation extras are available for environment setup.

**Missing pieces**

- It does not appear to be a complete site-ready Deception workflow out of the box.
- The DFT/VASP execution path needs local scheduler, module, license, queue, filesystem, and post-processing integration.
- We still need to confirm whether all paper examples are runnable from public data and whether long-running VASP jobs are submitted directly or generated for separate submission.

**Slurm/cloud wrapper feasibility**

Strong. The key stage boundaries are visible: analysis/claim generation, novelty/literature assessment, structure/DFT input generation, Slurm/VASP execution, quality checking, and failure recovery. We should be able to wrap the simulation stage in Slurm while leaving LLM/RAG or UI/CLI stages on cloud or a service node.

**Recommendation**

Use SciLink as the best scientific target for the next deeper audit and likely proof-of-concept. It has the best balance of agentic behavior, dynamic branching, scientific workload, and visible orchestration boundaries.

### 3. DP-GEN

Source checked: [DP-GEN README](https://github.com/deepmodeling/dpgen)

**Stage/module boundaries found**

- DP-GEN is organized around documented workflows: `dpgen run`, `init`, `simplify`, and `autotest`.
- The repo includes examples, JSON parameter/machine configuration patterns, documentation for run parameters, and modules for generator, dispatcher, data, database, and auto-test components.
- Core workflow stages naturally map to exploration, model deviation, labeling, training, and testing.

**Orchestration interface found**

- DP-GEN explicitly supports HPC systems including Slurm, PBS, LSF, and cloud machines.
- It is designed to prepare scripts, maintain job queues on HPC machines, and analyze results.
- It supports common simulation and electronic-structure tools such as DeePMD-kit, LAMMPS, Gromacs, AMBER, VASP, PWSCF, CP2K, SIESTA, Gaussian, Abacus, and PWmat.

**Missing pieces**

- Core DP-GEN is not a modern LLM-agentic workflow.
- It would satisfy dynamic HPC workflow readiness strongly, but not the "contains agents" requirement unless paired with an LLM wrapper.

**Slurm/cloud wrapper feasibility**

Excellent for HPC. It is already built around machine configuration and job dispatch. For our project, it is best treated as an HPC dynamic workflow baseline, or as a fallback if the team accepts a non-agentic core.

**Recommendation**

Keep DP-GEN as an HPC baseline and fallback. Do not promote it above SciLink for the agentic workflow example unless an LLM-agent wrapper with public runnable code is verified.

### 4. GenoMAS

Source checked: [GenoMAS README](https://github.com/Liu-Hy/GenoMAS)

**Stage/module boundaries found**

- Repository-level modules include `agents/`, `core/`, `download/`, `tools/`, `prompts/`, `metadata/`, and `utils/`.
- Data preparation includes a validator and download helpers.
- The agentic workflow has Action Units, role-specific agents, code execution, review, debugging, backtracking, and checkpoint/resume behavior.
- Outputs are separated into preprocess results, regression results, and logs.

**Orchestration interface found**

- Primary execution is through `python main.py`.
- Useful run modes include heterogeneous LLM configuration, open-source model/API mode, `--parallel-mode cohorts`, `--max-workers`, `--generate-action-units`, `--non-interactive`, and `--quick-test`.
- Data validation is exposed through `download/validator.py`.
- Checkpoint resume logic is documented for interrupted runs.

**Missing pieces**

- No native Slurm, Nextflow, Snakemake, Kubernetes, or cloud workflow interface was found in the checked repo evidence.
- Stage boundaries are conceptually strong, but execution appears concentrated behind `main.py` and internal agent/core modules.
- A Slurm wrapper would likely start with coarse-grained runs rather than clean stage-level task submission.

**Slurm/cloud wrapper feasibility**

Moderate. We can wrap data validation/download, quick-test, full `main.py` runs, and maybe cohort-parallel mode. However, fine-grained orchestration would require learning the internals of Action Units and the agent scheduler. It is more externally runnable than externally orchestratable.

**Recommendation**

Keep GenoMAS as a strong agentic-dynamic baseline. It is not the first choice for the boss's modular external-orchestration requirement unless the team is comfortable adding a wrapper layer around `main.py`.

### 5. AI Scientist v2

Source checked: [AI Scientist v2 README](https://github.com/SakanaAI/AI-Scientist-v2)

**Stage/module boundaries found**

- Distinct top-level stages: ideation, tree-search experiments, plotting/vision review, writeup, citation/review, and output publication artifacts.
- Tree-search code is separated under `ai_scientist/treesearch/`.
- Configuration lives in `bfts_config.yaml`.
- The main launcher is `launch_scientist_bfts.py`.

**Orchestration interface found**

- Ideation command: `python ai_scientist/perform_ideation_temp_free.py ...`.
- Main run command: `python launch_scientist_bfts.py ...`.
- Tree-search configuration exposes `num_workers`, `steps`, `max_debug_depth`, `debug_prob`, and `num_drafts`.
- Outputs include timestamped experiment folders, logs, tree visualization, and generated PDF.

**Missing pieces**

- No Slurm, Kubernetes, Nextflow, Snakemake, or cloud scheduler backend was found in the checked repo evidence.
- The README recommends sandboxing because the system executes LLM-written code.
- Per-node training/evaluation may be batch-job friendly, but the repo does not expose a cluster-native stage interface.

**Slurm/cloud wrapper feasibility**

Moderate. A coarse wrapper can submit the whole run to a GPU node. A finer Slurm design would require adapting tree-search workers or per-node experiment execution so frontier nodes become individual batch jobs. That is feasible research work but not ready out of the box.

**Recommendation**

Keep AI Scientist v2 as a useful dynamic tree-search benchmark, not the first HPC+cloud workflow target. It is strong for dynamic DAG behavior, weaker for immediate external orchestration.

### 6. AMLP / LLM-Assisted MLIP Wrapper Lead

Sources checked: [Emergent Mind page for arXiv 2509.21647](https://www.emergentmind.com/papers/2509.21647), [ResearchTrend page for arXiv 2509.21647](https://researchtrend.ai/papers/2509.21647), and repository search during this pass.

**Stage/module boundaries found**

- Public paper/search evidence describes an Automated Machine Learning Pipeline for MLIPs.
- Reported stages include structure input parsing, LLM-guided method selection, quantum-mechanical calculation setup, batch processing of results, automated AIMD generation, data formatting, MACE training/fine-tuning, and ASE-based validation.
- LLM agents assist electronic-structure code selection, input preparation, and output conversion.

**Orchestration interface found**

- No direct public runnable GitHub repository was identified during this pass.
- Search pages indicate a GitHub-related lead, but the exact repository was not confirmed from accessible repo inspection.

**Missing pieces**

- Public code location is unresolved.
- Without a repo, we cannot verify scripts, config files, scheduler integration, stage-level commands, or examples.

**Slurm/cloud wrapper feasibility**

Unclear. The paper-level workflow looks highly compatible with Slurm/HPC because it involves DFT, AIMD, model training, and validation, but implementation readiness cannot be assessed until a runnable codebase is found.

**Recommendation**

Do not promote AMLP yet. Keep it as a follow-up lead and only upgrade it if a public repository with runnable scripts/configs is verified.

### 7. cryoAgent

Source checked: bioRxiv preprint and exhaustive multi-channel repo search (May 2026).

**Paper identified**

- Title: *cryoAgent: An agentic workflow for robust and adaptive end-to-end cryo-EM image processing*
- Authors: Daoyi Li, Shaodi Yang, Qian Xiao, Tongxin Niu, Yan Zhang, Yun Zhu, Fei Sun (corresponding)
- Affiliations: Guangzhou Institutes of Biomedicine and Health (GIBH) + Institute of Biophysics, Chinese Academy of Sciences (Beijing). Fei Sun's lab.
- Posted: bioRxiv 2026-04-20, DOI [10.64898/2026.04.16.718662](https://doi.org/10.64898/2026.04.16.718662)
- arXiv ID: none (bioRxiv only)
- Funding: NSFC #32525005 + 3× Chinese National Key R&D programs

**Public repository status: NOT FOUND**

Exhausted: GitHub search ("cryoAgent", "cryo-EM agent RELION CTFFIND"), DuckDuckGo `site:github.com`, Bing, Google Scholar, ORCID, OpenAlex, Crossref, Semantic Scholar, Europe PMC, the Fei Sun lab page (`ibp.cas.cn/feilab`), first author Daoyi Li's GitHub `smallelephant9516` (15 repos, closest is `Magellon` — a Leginon-style data-collection app with no LLM/agent code), and `IBPCAS`/`feilab`/`feisun` GitHub orgs. bioRxiv full text is behind Cloudflare and the abstract carries no code-availability sentence; OpenAlex/Crossref full metadata exposes no `data-availability` URL.

The only GitHub hits matching "cryoAgent" are two unrelated personal projects by `Jing0715-fer` (`Cryoagent`, `cryoagent2`) — Flask + Claude API + PyMOL apps for cryo-EM **literature and structure viewing** with no RELION/cryoSPARC/CTFFIND/MotionCor subprocess calls; not the paper's repo.

**Slurm/cloud wrapper feasibility**

Unverifiable without code. Cryo-EM workloads are inherently HPC-native (RELION/cryoSPARC on SLURM) and the paper-described tool-use architecture is in principle compatible with separately-orchestrated steps, but the actual stage boundaries and dispatch path cannot be checked.

**Recommendation**

**Drop from current candidate set.** Re-check in 3-6 months if v2 of the preprint releases code. Worth flagging early: the corresponding author is at CAS and the work is funded entirely by Chinese national programs, so even when/if code drops, scheduling on a US DOE HPC cluster (Deception) may carry export/policy friction worth raising with the PI in advance. If we want to keep a cryo-EM candidate in the shortlist, the better-bet sibling work is `westlake-repl/Cryo-IEF` (public, integrates with cryoSPARC, but no LLM agent — would only satisfy criterion 1 weakly).

### 8. HyperFlow / 1000genome-workflow-composer

Sources checked: [hyperflow-wms/hyperflow](https://github.com/hyperflow-wms/hyperflow), [hyperflow-wms/1000genome-workflow](https://github.com/hyperflow-wms/1000genome-workflow), [Balis et al. arXiv:2604.21910](https://arxiv.org/html/2604.21910).

**Two-repo split**

This candidate is a pair of related repositories, not one project:

- **Core HyperFlow WMS** (`hyperflow-wms/hyperflow`) — JSON-based scientific workflow engine, Node.js, Bartosz Balis et al. (AGH Krakow). Latest release v1.8.0, Nov 2025 — actively maintained. Foundational paper: *Balis, "HyperFlow: A model of computation, programming approach and enactment engine for complex distributed workflows,"* FGCS 2016. **Procedural engine — no LLM agents.** `grep -ri llm|agent|openai|anthropic` returns nothing in the core.
- **Workflow Composer** (`hyperflow-wms/1000genome-workflow/workflow-composer`) — agentic layer paired with core HyperFlow. Companion to *Balis, Orzechowski, Kica, Dygas, Kuszewski, "From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation,"* **arXiv:2604.21910, Apr 2026**. Adds an LLM-driven Workflow Composer that emits `workflow.json` consumed by core HyperFlow.

**Stage/module boundaries found**

- JSON workflow specification (`workflow.json`): a list of `processes`, each with a `function` and an `executor` block specifying an executable + args (e.g., `hyperflow/examples/Montage10k/workflow.json` invokes `mProjectPP` as a syscommand). Stages are independent OS processes/containers, not class methods — ideal for SLURM/cloud orchestration.
- The Composer (Python) emits the JSON spec; the engine (Node.js) executes it. Clean separation.

**Orchestration interface found**

- Composer CLI: `pip install workflow-composer[llm]` → `workflow-composer compose "<NL question>"` produces `workflow.json`. Implementation: `workflow-composer/src/workflow_composer/interpretation/llm_interpreter.py` uses LiteLLM + Instructor with Pydantic-typed `ResearchIntent` extraction; default model `gemini/gemini-2.0-flash`; consults markdown "Skills" in `workflow-composer/src/workflow_composer/skills/` (populations, genomic-regions, data-sources, research-contexts). Also exposes `mcp_server.py` for MCP integration.
- Engine CLI: `npm install -g @hyperflow/hyperflow` → `redis-server &` → `hflow run ./examples/Sqrsum`.
- Engine backends in `hyperflow/functions/`: `k8sCommand.js`, `awsFargateCommand.js`, `awsLambdaCommand.js`, `amqpCommand.js`, `redisCommand.js`, `RESTServiceCommand.js`, `commandLocalMock.js`. Kubernetes is the production target; AWS Fargate/Lambda supported.

**Agent roles (per arXiv:2604.21910)**

Four agent roles described, with shipped code in the workflow-composer repo:

- **Conductor** — orchestrates the multi-agent pipeline.
- **Workflow Composer** — extracts `ResearchIntent` from NL, composes the workflow DAG by reading Skill markdown.
- **Deployment Service** — emits the runnable `workflow.json` for the engine.
- **Execution Sentinel** — monitors execution and feeds back errors.

**Scaling knobs**

The PI's scalability criterion (parallelism, nodes, tasks, input size) is where HyperFlow + Composer pull ahead of the other candidates.

*Engine side (`hyperflow-wms/hyperflow`):*

- Per-process `parlevel` in `workflow.json` (e.g., `examples/Sqrsum/workflow.json: "parlevel": 1`) — explicit parallelism level per stage.
- Per-process `firingLimit` (e.g., `examples/BagOfJobs/workflow.json: "firingLimit": 1`) — rate-limit process firings.
- 17 `HF_VAR_*` env vars covering admission control, resource requests, and cloud-bursting:
  - **Admission controller** (`functions/kubernetes/k8sAdmissionController.js`): `HF_VAR_ADMISSION_BURST`, `HF_VAR_ADMISSION_FILL_RATE`, `HF_VAR_ADMISSION_PENDING_MAX`, `HF_VAR_ADMISSION_ADAPTIVE`, `HF_VAR_ADMISSION_CONTROLLER` — global concurrency cap, rate-limiting, pending-pod ceiling, adaptive scaling.
  - **Per-task resources** (`functions/k8sCommand.js`): `HF_VAR_CPU_REQUEST`, `HF_VAR_MEM_REQUEST`, plus per-process overrides via `context.executor.cpuRequest` / `context.executor.memRequest`.
  - **Retry / backoff**: `HF_VAR_BACKOFF_LIMIT`.
  - **Cloud-bursting**: `HF_VAR_REMOTE_CLUSTER`, `HF_VAR_KUBE_CONFIG_PATH`, `HF_VAR_PARTITION_CONFIG_DIR` — in `functions/k8sCommand.js:21-26`, a process whose partition matches `HF_VAR_REMOTE_CLUSTER` is automatically dispatched to a second Kubernetes cluster.
- `BagOfJobs` example pattern (`examples/BagOfJobs/workflow.json`): concurrency-limited parallel job-set execution.

*Composer side (`workflow-composer/src/workflow_composer/cli.py`):*

- `--parallelism {small,medium,large}` — named **PRESETS** controlling individuals-jobs-per-chromosome.
- `--ind-jobs N` — explicit numeric override for the individuals-jobs scale.
- `--populations GBR,EUR,AFR` — population filter (which populations to include in the workflow).
- `--max-samples-per-pop N` — input-size cap per population.
- `compose "<NL question>"` — LLM-driven DAG composition can itself adjust scale based on the research question.

This is the most fine-grained scaling story of any candidate: per-process `parlevel` + global admission controller at the engine layer, plus parallelism presets + input-size knobs at the composition layer.

**Missing pieces**

- **`grep -ri slurm` returns nothing** in either repo — no SLURM backend on Deception. Would need to write one (likely a new `functions/slurmCommand.js` returning an `sbatch` wrapper, or bridging via the existing K8s/Fargate paths).
- LLM controls *parameters and which DAG to assemble from a skill catalog*, not arbitrary DAG topology at runtime — somewhat narrower "dynamic" than GenoMAS-style retraction or SciLink-style novelty-gated fan-out.

**Slurm/cloud wrapper feasibility**

Mixed. Composer + engine are clean and modular; backend gap is real but well-scoped — writing a SLURM `function` in `hyperflow/functions/` is a contained piece of work, plausibly a real PoC contribution from our side. Cloud side (K8s/Fargate) already works out of the box.

**Recommendation**

Keep HyperFlow-Composer in the shortlist as an emerging candidate. The demo workflow is **1000 Genomes** — same one the PI's group has prior experience with — which gives us a clean "static-DAG vs LLM-composed-DAG" narrative on a workload our team already knows. The missing SLURM backend is a feature, not a bug: it lets us own the hybrid-HPC integration layer rather than borrowing someone else's scheduler glue.

## Final Recommendation (revised May 11, 2026)

1. **Primary scientific target: SciLink.** Best match for the PI's full criteria: agentic, dynamic, modular, scientifically meaningful, with shipped SLURM/PBS/LSF dispatcher (`scilink/hpc/scheduler.py`) and per-stage CLI. Closest to deployable on Deception out of the box.
2. **Orchestration substrate or harness: FlowAgent.** Strongest example of the interface style we want; ships SLURM/cgat/K8s/Nextflow/Snakemake executors and bundled bioinformatics workflows. Useful as the framework around which we test alternative scheduling strategies.
3. **Emerging candidate: HyperFlow / Workflow Composer.** Pair of repos with clean Composer→Engine separation; agents are genuine (Conductor/Composer/Deployment/Sentinel); demo workflow is 1000 Genomes (which the PI's group already knows from prior static-pipeline work). Missing SLURM backend is well-scoped to fill — turns into a clean PoC contribution.
4. **Strong agentic baseline, contingent on refactor: GenoMAS.** Still the richest multi-agent retraction pattern in the candidate set, but the new orchestrability gate now requires ~1–2 weeks of work to externalize stages from the in-process asyncio loop. Promote only if the refactor cost is acceptable.
5. **Dynamic tree-search benchmark: AI Scientist v2.** Unchanged. Useful for studying dynamic workflow shape, not the first HPC+cloud target.
6. **HPC dispatcher fallback only: DP-GEN.** Excellent for HPC dispatch and dynamic active learning, but AL loop is one in-process while-loop and no LLM agent in the core. Use only if we need a non-agentic dynamic-DAG baseline.
7. **Do not pursue: AMLP.** Repo is now identified (`adamlaho/AMLP`) but is monolithic — two 5600-line entry scripts with no orchestration shipped.
8. **Drop until v2: cryoAgent.** No public code anywhere despite exhaustive search. Re-check in 3–6 months.

## Next Audit Step (revised May 11, 2026)

Three parallel deeper dives now warranted:

**1. SciLink VASP path (primary, unchanged):**

- Identify the exact VASP example command flow.
- Inspect generated per-case SLURM scripts (`examples/vasp/benchmark_suite.py`).
- Map stages to a proposed hybrid execution plan: cloud/service node for LLM/RAG/analysis orchestration, Deception SLURM for VASP jobs, shared storage for generated inputs/outputs.
- Record the minimal proof-of-concept path using one small example dataset and one generated VASP case.

**2. GenoMAS modularization scoping (decision-gate):**

- Estimate the LOC and time cost to extract per-stage commands from `Environment.run` (`environment.py:221-387`) into separately-submittable SLURM jobs.
- Identify the stage-state schema needed to serialize PI/CodeReviewer/DomainExpert message state across job boundaries.
- Decide whether the ~1–2 week refactor is worth the multi-agent retraction story, or whether we accept GenoMAS as an in-process baseline only.

**3. HyperFlow-Composer SLURM backend feasibility:**

- Read `hyperflow/functions/k8sCommand.js` and `awsFargateCommand.js` as templates.
- Design a `slurmCommand.js` that returns an `sbatch` wrapper for each `process` in the JSON spec.
- Validate against the 1000 Genomes demo workflow.
- Time-estimate: 1–3 days for a working PoC backend (the existing K8s/Fargate functions are short — ~100-200 lines each).
