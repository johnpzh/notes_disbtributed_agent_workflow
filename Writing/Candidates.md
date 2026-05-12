
# HyperFlow-1000Genome

HyperFlow is a Workflow Management System (WMS) (https://github.com/hyperflow-wms/hyperflow). It takes a `workflow.json` file as input to execute the workflow.
The Workflow Composer (https://github.com/hyperflow-wms/1000genome-workflow/tree/main/workflow-composer) is a **helper** program to generate the **`workflow.json` file** of 1000 Genomes workflow. It can transforms **natural language research question** or data files into the `workflow.json` file. For example, the a researcher can ask "**Do European and African populations show different mutation patterns in the HLA region?**" Then the Workflow Composer will do **Interpret** (based on an LLM), **Plan**, **Extract**, and **Generate**, eventually generate the `workflow.json` file. Then the file can be submit to **HyperFlow** for execution on **computer infrastructure** (Kubernetes, HPC cluster, or local Docker for testing).

So the Workflow Composer is not a workflow for execution. In contrast, it uses LLM to generate the executable 1000 Genomes workflow (a fixed workflow, not agentic). I am not sure if the Workflow Composer is what we are looking for.


# FlowAgent
FlowAgent is a Workflow Management System (WMS) rather than a particular workflow. It uses LLMs to plan workflows from natural languages. The generated workflow can be executed on local shell, on HPC by Slurm or cgat-core, or using Nextflow or Snakemake.
For example,
```bash
# Shell workflow (default): plan and run via existing workflow stack
flowagent prompt "Analyze RNA-seq with Kallisto; FASTQs in . ; reference transcriptome at ref.fa" \
  --checkpoint-dir workflow_state
  
# Nextflow: generate + validate + run (requires `nextflow` on PATH)
flowagent prompt "RNA-seq QC and quantification" --pipeline-format nextflow --profile docker

# Snakemake: generate only
flowagent prompt "variant calling outline" --pipeline-format snakemake --no-execute
```

## `prompt` options https://github.com/EnteloBio/flowagent#prompt-options

| Option                                                          | Description                                                                                         |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `--checkpoint-dir DIR`                                          | Store / load checkpoints for resume.                                                                |
| `--resume`                                                      | Resume from checkpoint in `DIR`.                                                                    |
| `--force-resume`                                                | Run all steps even if some appear complete.                                                         |
| `--analysis-dir DIR`                                            | Analyze existing results instead of running a new workflow.                                         |
| **`--pipeline-format {shell,nextflow,snakemake}`**              | Generate shell steps (default path), or emit Nextflow/Snakemake under `flowagent_pipeline_output/`. |
| **`--profile NAME`**                                            | Nextflow profile (e.g. `local`, `docker`, `singularity`, `slurm`).                                  |
| `--no-execute`                                                  | With Nextflow/Snakemake: write files only, do not run the engine.                                   |
| **`--executor {local,cgat,hpc,kubernetes,nextflow,snakemake}`** | Override `EXECUTOR_TYPE` for this process (shell path uses internal executor wiring).               |
| `--hpc-system {slurm,sge,torque}`                               | Intended for HPC configuration (see settings).                                                      |

## Caveats
One problem of FlowAgent (and HyperFlow) is that they are workflow management system. They are not scientific workflows by themselves. Ideally, the candidate itself should be a scientific workflow that 
1. contains agents,
2. easy to be orchestrated,
3. easy to scale by using parallelism, nodes, and input sizes. 

# SciLink (the new hope)