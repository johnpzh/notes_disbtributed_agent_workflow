---

---

| Workflows | Caveats | Strengths |
| --------- | ------- | --------- |
|           |         |           |

# [GenoMAS](https://github.com/Liu-Hy/GenoMAS)
GenoMAS is a multi-agent LLM framework for end-to-end automated **gene expression** analysis.
## Caveats
Its orchestration might be not easy. It uses a single entry:
```bash
python main.py --version exp1 --model gpt-5-mini-2025-08-07 --api 1
```

-------
# [HyperFlow-1000Genome](https://github.com/hyperflow-wms/hyperflow)
HyperFlow is a Workflow Management System (WMS). It takes a `workflow.json` file as input to execute the workflow.
The Workflow Composer (https://github.com/hyperflow-wms/1000genome-workflow/tree/main/workflow-composer) is a **helper** program to generate the **`workflow.json` file** of 1000 Genomes workflow. It can transforms **natural language research question** or data files into the `workflow.json` file. For example, the a researcher can ask "**Do European and African populations show different mutation patterns in the HLA region?**" Then the Workflow Composer will do **Interpret** (based on an LLM), **Plan**, **Extract**, and **Generate**, eventually generate the `workflow.json` file. Then the file can be submit to **HyperFlow** for execution on **computer infrastructure** (Kubernetes, HPC cluster, or local Docker for testing).
## Caveats
So the Workflow Composer is not a workflow for execution. In contrast, it uses LLM to generate the executable 1000 Genomes workflow (a fixed workflow, not agentic). 

-------
# [FlowAgent](https://github.com/EnteloBio/flowagent)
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

`prompt` options https://github.com/EnteloBio/flowagent#prompt-options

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
One problem of FlowAgent (and HyperFlow) is that they are workflow management systems. They are not scientific workflows by themselves. Ideally, the candidate itself should be a scientific workflow that 
1. contains agents,
2. easy to be orchestrated,
3. easy to scale by using parallelism, nodes, and input sizes. 

-------
# [SciLink](https://github.com/ziatdinovmax/SciLink)
SciLink use three agents to automate experimental design, data analysis, and iterative optimization workflows.
SciLink provides an example about VASP https://github.com/ziatdinovmax/SciLink/tree/main/examples/vasp. VASP is a materials-physics software package for electronic-structure calculations, most often density functional theory (DFT). 

The overall procedure of the example is
1. Run `benchmark_suite.py` to generate Bash Slurm script.
2. Submit the Slurm script.
3. Run `e2e_pipeline.py` to analysis the results.

## Caveats
The 1st and 3rd steps use LLMs. The orchestration probably can happen in the 2nd step.
I have executed the 1st step, but the 2nd step requires the VASP library. According to RC support, VASP software requires a paid license.


-------
# [ChemReasoner](https://github.com/pnnl/chemreasoner)
ChemReasoner is used to discover catalysts via LLMs and computational chemistry. 
![[ChemReasoner_Overview.png]]
It provides an example to reproduce its ICML paper results (https://github.com/pnnl/chemreasoner/blob/master/src/scripts/run_icml_queries.py). To run the python script, there is its run script (https://github.com/pnnl/chemreasoner/blob/master/src/launch_scripts/run_icml.sh):
```bash
#!/bin/bash
python src/scripts/put_adsorption_into_db.py

python src/scripts/run_icml_queries.py --savedir <results directory> \
    --dataset-path data/input_data/dataset.csv \
    --start-query <index of starting query> \
    --end-query <index of ending query> \
    --depth 5 \
    --policy coherent-policy \
    --max-num-actions 10 \
    --policy-max-attempts 3 \
    --reward-function simulation-reward \
    --penalty-value -10 \
    --nnp-class oc \
    --num-slab-samples 16 \
    --num-adslab-samples 16 \
    --reward-max-attempts 3 \
    --gnn-model gemnet-t \
    --gnn-traj-dir <path to save trajectories> \
    --gnn-batch-size 40 \
    --gnn-device cuda \
    --gnn-ads-tag 2 \
    --gnn-fmax 0.05 \
    --gnn-steps 64 \
    --search-method beam-search \
    --num-keep 6 \
    --num-generate 8\
    --dotenv-path <path to azure OpenAI .env file> \
    --llm gpt-4
```
## Caveats
It seems not easy to orchestrate the workflow. The entry point is a single python script `run_icml_queries.py`.

-------
# [Foam-Agent](https://github.com/csml-rpi/Foam-Agent)
Foam-Agent is a automation workflow for the entire OpenFOAM-based CFD simulation workflow.
CFD (Computational Fluid Dynamics) is the numerical solution of the Navier-Stokes equations (mass, momentum, and energy conservation for a continuum fluid) over a discretized geometry.
OpenFOAM (Open Field Operation and Manipulation) is a widely used open-source CFD package, which is canonical HPC.
CFD is a textbook agentic-workflow target. Traditional workflow needs a domain expert iterates the computation, tweak the entry, and resubmit it. The iteration loop is the review-retry pattern that Foam-Agent automates.

Foam-Agent starts its automation workflow from natural language description, such as
```plain
Do an incompressible lid-driven cavity flow with viscosity nu = 1e-5 m^2/s.
Domain: 1x1x0.1 cube, mesh 100x100x1.
Top wall (movingWall) at U=1 m/s, other walls no-slip.
Run from 0 to 10 with dt=0.005, write every 100 steps.

Use SLURM on the Deception cluster.
Account: <your_pnnl_charge_code>
Partition: shared
Nodes: 2
Tasks per node: 32
Time limit: 02:00:00
```

It has a single entry for the end-to-end run
```bash
python foambench_main.py --output ./output --prompt_path ./user_requirement.txt
```

Under the hood, it seems to have multiple agents
1. Architect (planner)
2. Input Writer
3. Runner 
4. Reviewer
Among them, the Runner can use LLMs to generate Slurm script and submit it, then monitors the job queue.

## Caveats
It uses a single entry. Not sure how easy to change its orchestration of different agents. The orchestration of the Slurm script generated by Runner should be easy to change, which seems to be similar to SciLink. Overall, it looks more complicated than SciLink.

-------
# [BioMaster](https://github.com/ai4nucleome/BioMaster)
BioMaster is a automation workflow for the bioinformatics workflows. It uses agents Plan, Task, Debug, and Check to automates data preprocessing, alignment, variant calling, and downstream analysis.

Inside the `config.yaml` file, we can set `data.files` or `data.goal` (natural-language description of the desired analysis) as the input, then run the workflow by

```bash
python run.py config.yaml 
```

## Caveats
BioMaster seems not to use Slurm scripts in its workflow. It also only has a single entry.