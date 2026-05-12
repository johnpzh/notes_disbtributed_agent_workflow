# Refined Search Strategy from Review Comments

The review comments change the search target from "interesting agentic scientific workflows" to "agentic, dynamic scientific workflows that are also externally orchestratable." The new example should not look like 1000 Genomes, Montage, PyFLEXTRKR, or other fixed DAG workflows where every stage always runs. It should have runtime decisions: branching, skipping, retries, backtracking, adaptive task creation, or conditional fan-out.

## Hard Gates for the Next Search Pass

1. **Agentic workflow**: the repository or paper must describe agents, an LLM agent loop, planner/executor/evaluator roles, multi-agent coordination, RAG/tool-use agents, or agentic error recovery.
2. **Dynamic DAG**: the workflow must change based on intermediate results. Good signs include branch/skip/retry, quality gates, novelty gates, tree search, iterative repair, uncertainty gates, or adaptive fan-out.
3. **Orchestration-ready implementation**: the code should expose stage-level scripts/programs, workflow-engine files, Slurm/cloud/Kubernetes scripts, or clear instructions for running stages in order.
4. **Hybrid HPC+cloud relevance**: at least one stage should naturally fit HPC and at least one should naturally fit cloud/API/service execution, or the repo should already support one side and be easy to extend to the other.
5. **Mixed bottlenecks**: prefer workflows with at least two of data movement/IO, model or LLM inference, GPU/CPU compute, simulation, or external API/RAG bottlenecks.
6. **Skip SRAgent/scBaseCount**: it is a strong candidate technically, but it is already assigned to a colleague.

## Evidence to Capture for Each Candidate

- Named agents and agentic pattern: planner, executor, reviewer, RAG, reflection, tool use, multi-agent coordination.
- Dynamic behavior: what causes a branch, skip, retry, backtrack, tree expansion, or conditional task spawn.
- Stage boundaries: which scripts/modules/programs correspond to workflow stages.
- Orchestration interface: Slurm scripts, workflow engine files, Kubernetes/cloud config, CLI commands, examples, or documented step order.
- Inputs and outputs per stage: files, databases, object stores, APIs, generated scripts, checkpoints.
- Resource split: what runs on HPC, what runs on cloud, what needs internet, what needs GPUs, and what can run as CPU batch jobs.
- Bottleneck evidence: data volume, LLM call count/cost, model inference scale, simulation/training scale, queue/runtime notes.

## Search Query Patterns

- `"agentic workflow" "Slurm" "GitHub" scientific`
- `"multi-agent" "scientific workflow" "Nextflow" OR "Snakemake"`
- `"LLM agent" "HPC" "workflow" "GitHub"`
- `"LangGraph" "scientific workflow" "Slurm" OR "Kubernetes"`
- `"agent" "dynamic DAG" "scientific workflow"`
- `"autonomous scientist" "workflow" "scripts" "GitHub"`
- `"LLM" "workflow orchestration" "HPC" "cloud"`
- `"multi-agent" "DFT" "workflow" "Slurm"`
- `"agentic" "cryo-EM" "workflow" "GitHub"`
- `"LLM agent" "bioinformatics pipeline" "Slurm" OR "Nextflow"`

## Repository Triage Commands

After finding a repo, immediately search for orchestration and modularity evidence:

```bash
rg -n "sbatch|#SBATCH|SLURM|PBS|LSF|nextflow|Snakefile|snakemake|CWL|WDL|argo|kubernetes|k8s|ray|dask|submit|workflow|pipeline|DAG|retry|branch|skip|checkpoint" .
rg -n "agent|planner|executor|reviewer|critic|reflection|LangGraph|CrewAI|AutoGen|tool" .
rg --files | rg "scripts|examples|workflows|pipelines|slurm|submit|run_|Dockerfile|compose|requirements|environment|pyproject|nextflow.config|Snakefile"
```

## Immediate Next Search Pass

1. Re-audit the current top candidates under the new orchestration gate: SciLink, GenoMAS, AI Scientist v2, FlowAgent, and DP-GEN plus its LLM-wrapper lead.
2. For each, record whether stage boundaries are already separate scripts/programs or only internal functions/classes.
3. Promote candidates where we can sketch a Slurm/cloud orchestration plan from documented commands in less than one day.
4. Demote candidates that are architecturally attractive but lack public code, scripts, or runnable examples.
5. Use FlowAgent as a reference for the kind of orchestration interface we want, even if it is not the final scientific workload.
