# Example Name
## Material
- Paper link:
- Code link:

## Overview. Summarize this workflow in a few sentences.

## Selection fit. Overall, is this a strong, partial, or weak candidate? Which required criteria are satisfied, missing, or unknown?

## Does the workflow have agents? If so, describe what agents do and what agentic pattern each follows (e.g., RAG, tool-use, planning, reflection, multi-agent coordination). Single-agent is acceptable if it covers the criteria below across its stages.

## Does the workflow have data-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they are IO-bound due to data transfer, retrieval, RAG, or other data movement.

## Does the workflow have inference-intensive tasks? Inference covers two patterns: (a) **trained-model batched inference** — an already-trained predictor (CNN, foundation model, MLIP, etc.) called many times per stage on batched data; and (b) **high-volume LLM/agent calls** — many LLM or agent invocations across stages or tight loops where the cumulative call count, token volume, or API cost dominates the stage. A single one-off LLM/tool call does *not* count. For each pattern present, name the model(s), give a rough call count per workflow run, note whether the workload is batched, and state whether inference is the dominating cost of that stage.

## Does the workflow have compute-intensive tasks? If so, describe what the tasks do, their rough scale, and whether they create a separate compute bottleneck from data movement or inference.

## DAG pattern. Describe the workflow's DAG: is it static or dynamic (do stages spawn or change based on intermediate results)? What overall pattern does it represent (linear pipeline, fan-out/fan-in, iterative refinement, hierarchical, etc.)?

## Orchestration readiness. Are workflow stages modularized into separate scripts/programs, workflow-engine files, or documented commands? Are Slurm/cloud/Kubernetes scripts already present, or could we write them without extracting stages from one large main function?

## Candidate-set role. What distinct dynamic DAG pattern or optimization opportunity does this workflow contribute compared with the other selected workflows?

## HPC/cloud feasibility. What are the runtime/infra requirements (GPU, container, external APIs, internet access, data dependencies)? Could this be deployed on HPC (e.g., Deception), cloud, or both?

## Improvement opportunities. Where are the obvious bottlenecks (data movement, IO, inference throughput, agent coordination)? What improvement angles look promising in a dynamic-workflow / hybrid HPC+cloud setting?

-------
