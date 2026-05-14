---

---

# Brief Summary

| ID  | Workflows                                                              | Domain                                                            | Weaknesses                                                                                                                                 | Strengths                                                                                                                                                     |
| --- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | [GenoMAS](https://github.com/Liu-Hy/GenoMAS)                           | Gene expression analysis                                          | 1. Single entry file. Might not easy to <br>orchestrate and scale.                                                                         | 1. Multiple agents.                                                                                                                                           |
| 2   | [SciLink](https://github.com/ziatdinovmax/SciLink)                     | Material-physics, density <br>functional theory (DFT)             | 1. Agents are only used to generate <br>Slurm script and analysis results.<br>2. VASP software requires a paid license.                    | 1. Has 2 scripts for 2 steps. One script <br>generate Slurm script.<br>2. Developed by PNNL                                                                   |
| 3   | [HyperFlow-<br>1000Genome](https://github.com/hyperflow-wms/hyperflow) | 1000Genomes is an <br>example                                     | 1. The agent is only used to generate <br>the `workflow.json` file.<br>2. Need HyperFlow to run the workflow.                              | 1. The Example 1000 Genomes workflow is <br>one of our experienced workflows.                                                                                 |
| 4   | [FlowAgent](https://github.com/EnteloBio/flowagent)                    | Bioinformatics                                                    | 1. Benchmark examples use single entry <br>Python files.                                                                                   | 1. Looks very mature<br>2. Multiple agents to plan, execute, and<br>analyze.<br>3. Support execution by Slurm, Nextflow, <br>and Kubernetes, etc (by agents). |
| 5   | [ChemReasoner](https://github.com/pnnl/chemreasoner)                   | Computational chemistry, <br>density  functional theory <br>(DFT) | 1. Agent is only used to generate<br>hypothesis.<br>2. Single entry Python file.                                                           | 1. Developed by PNNL.                                                                                                                                         |
| 6   | [Foam-Agent](https://github.com/csml-rpi/Foam-Agent)                   | Computational Fluid <br>Dynamics (CFD)                            | 1. Single entry Python file.<br>                                                                                                           | 1. Multiple agents to plan, execute, and <br>analyze.<br>2. An agent generate Slurm scripts, <br>submit them, and monitor the job status.                     |
| 7   | [BioMaster](https://github.com/ai4nucleome/BioMaster)                  | Bioinformatics                                                    | 1. Single entry Python file.                                                                                                               | 1. Multiple agents and support RAG                                                                                                                            |
| 8   | [AI Scientist v2](https://github.com/sakanaai/ai-scientist-v2)         | General scientific research                                       | 1. Single entry Python file.                                                                                                               | 1. Multiple agents                                                                                                                                            |
| 9   | [SimAgents](https://github.com/xwzhang98/SimAgents)                    | Cosmological simulation                                           | 1. Not have the simulation part, but only<br>the pre-process and post-process.                                                             | 1. Has `utils/slurm_utils.py` for Slurm <br>submission, but not used in the example.                                                                          |
| 10  | [AutoLabs](https://github.com/pnnl/AutoLabs)                           | Chemistry                                                         | 1. Not a scientific workflow, but a chat<br>app to generate scientific plan.<br>2. Seems not fully ready to use.                           | 1. Developed by PNNL.                                                                                                                                         |
| 11  | [LLM4HEP](https://huggingface.co/HWresearch/LLM4HEP)                   | High Energy Physics (HEP)                                         | 1. Need Lawrence Berkeley National <br>Laboratory's CBORG API to access <br>various LLM models (or need change<br>the code to bypass this) | 1. The workflow is tested on NERSC.<br>2. Support Slurm and Snakemake.<br>3. Seems promising for orchestration <br>and scaling.                               |
| 12  | [DynaMate (protein)](https://github.com/schwallergroup/DynaMate)       | Molecular dynamics <br>simulations                                | 1. Single entry Python file.                                                                                                               | 1. Automate GROMACS workflow that<br>seems natural to scale.                                                                                                  |
| 13  | [Agentomics](https://github.com/BioGeMT/agentomics-ml)                 | Biomedical                                                        | 1. Best for Docker available<br>2. Single entry Bash file.                                                                                 | 1. Output a trained model and scripts                                                                                                                         |
Possible top three but not sure:
1. (4) FlowAgent
2. (6) Foam-Agent
3. (11) LLM4HEP

-------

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

```bash
# From natural language
g1kwf compose "Compare EUR vs AFR populations in the HLA region"

# From data files
g1kwf generate --data-csv data.csv --populations-dir data/populations -o workflow.json
```
## Caveats
So the Workflow Composer is not a workflow for execution. In contrast, it uses LLM to generate the executable 1000 Genomes workflow (a fixed workflow, not agentic). 

-------
# [FlowAgent](https://github.com/EnteloBio/flowagent)
FlowAgent is a **Workflow Management System (WMS)** rather than a particular workflow. It uses LLMs to plan workflows from natural languages. The generated workflow can be executed on local shell, on HPC by Slurm or cgat-core, or using Nextflow or Snakemake.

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

| Option                                                               | Description                                                                                             |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `--checkpoint-dir DIR`                                               | Store / load checkpoints for resume.                                                                    |
| `--resume`                                                           | Resume from checkpoint in `DIR`.                                                                        |
| `--force-resume`                                                     | Run all steps even if some appear complete.                                                             |
| `--analysis-dir DIR`                                                 | Analyze existing results instead of running a new workflow.                                             |
| **`--pipeline-format`<br>`{shell,nextflow,snakemake}`**              | Generate shell steps (default path), or <br>emit Nextflow/Snakemake under `flowagent_pipeline_output/`. |
| **`--profile NAME`**                                                 | Nextflow profile (e.g. `local`, `docker`, `singularity`, `slurm`).                                      |
| `--no-execute`                                                       | With Nextflow/Snakemake: write files only, do not run the engine.                                       |
| **`--executor`<br>`{local,cgat,hpc,kubernetes,nextflow,snakemake}`** | Override `EXECUTOR_TYPE` for this process <br>(shell path uses internal executor wiring).               |
| `--hpc-system {slurm,sge,torque}`                                    | Intended for HPC configuration (see settings).                                                          |

## Caveats
One problem of FlowAgent (and HyperFlow) is that they are workflow management systems. They are not scientific workflows by themselves. Ideally, the candidate itself should be a scientific workflow that 
1. contains agents,
2. easy to be orchestrated,
3. easy to scale by using parallelism, nodes, and input sizes. 

-------
# [SciLink](https://github.com/ziatdinovmax/SciLink)
SciLink use three agents to automate experimental design, data analysis, and iterative optimization workflows.

SciLink provides an example about **VASP** https://github.com/ziatdinovmax/SciLink/tree/main/examples/vasp. VASP is a materials-physics software package for electronic-structure calculations, most often density functional theory (DFT). 

The overall procedure of the example is
1. Run `benchmark_suite.py` to generate Bash Slurm script.
2. Submit the Slurm script.
3. Run `e2e_pipeline.py` to analysis the results.

## Caveats
The 1st and 3rd steps use LLMs. The orchestration probably can happen in the 2nd step.
I have executed the 1st step, but the 2nd step requires the VASP library. According to RC support, VASP software requires a paid license.


-------
# [ChemReasoner](https://github.com/pnnl/chemreasoner)
ChemReasoner is used to discover catalysts via LLMs and **computational chemistry**. 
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
Foam-Agent is a automation workflow for the entire **OpenFOAM-based CFD simulation workflow**.

**CFD (Computational Fluid Dynamics)** is the numerical solution of the Navier-Stokes equations (mass, momentum, and energy conservation for a continuum fluid) over a discretized geometry.

**OpenFOAM (Open Field Operation and Manipulation)** is a widely used open-source CFD package, which is canonical HPC.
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
BioMaster is a automation workflow for the **bioinformatics workflows**. It uses agents Plan, Task, Debug, and Check to automates data preprocessing, alignment, variant calling, and downstream analysis.

Inside the `config.yaml` file, we can set `data.files` or `data.goal` (natural-language description of the desired analysis) as the input, then run the workflow by

```bash
python run.py config.yaml 
```

## Caveats
BioMaster seems not to use Slurm scripts in its workflow. It also only has a single entry.

-------
# [AI Scientist v2](https://github.com/sakanaai/ai-scientist-v2)
AI Scientist-v2 is an end-to-end agentic system that generates hypotheses, runs experiments, analyzes data, and **writes scientific manuscript**. It takes a topic, a research area, or a theme as input, then it runs autonomously. It contains an example about the best-first tree search (BFTS).
```bash
python launch_scientist_bfts.py \
 --load_ideas "ai_scientist/ideas/my_research_topic.json" \
 --load_code \
 --add_dataset_ref \
 --model_writeup o1-preview-2024-09-12 \
 --model_citation gpt-4o-2024-11-20 \
 --model_review gpt-4o-2024-11-20 \
 --model_agg_plots o3-mini-2025-01-31 \
 --num_cite_rounds 20
```

## Caveats
It only has a single entry.

-------
# [SimAgents](https://github.com/xwzhang98/SimAgents)
SimAgents is for automating cosmological simulation workflows. It combines multiple agents to extract simulation parameters **from scientific papers**, generate visualizations, and create 3D density field plots from massive parallel cosmological simulation data. 

## Caveats
However, the code repository seems not to have the part of cosmological simulation (MP-Gadget simulation). SimAgents just extract the parameters and generate visualizations from the simulation results, but does not control the actual simulation.
```bash
# Test parameter extraction
python workflows/run_example_extraction.py

# Test visualization
python workflows/visualization_workflow.py

# Test complete workflow
python workflows/complete_visualization_workflow.py
```

-------
# [AutoLabs](https://github.com/pnnl/AutoLabs)

AutoLabs is a Streamlit-based chat UI that converts a chemist's natural-language experiment description into an XML/LSR file consumed by a proprietary PNNL robotic platform. It is not that like a autonomous scientific workflow. Streamlit is a framework that turns Python code into shareable web apps. 

The pipeline of AutoLabs is
1. Chemist describes experiment. Agents iterate the plan via Streamlit chat.
2. Chemist clicks "Create LSR" button. LSR file is downloaded and (manually) handed off to robotic hardware.

## Caveats
Basically, AutoLabs is a web app for now, not a real scientific workflow
```bash
streamlit run app.py
```

--------
# [LLM4HEP](https://huggingface.co/HWresearch/LLM4HEP)
LLM4HEP uses agents to automate a representative high energy physics (HEP) analysis. Using the Higgs boson diphoton cross-section measurement as a case study with ATLAS Open Data, LLM4HEP combines an LLM-based supervisor–coder agent with the `Snakemake` workflow manager. The agent autonomously generates, executes, and iteratively corrects analysis code in response to user instructions.

It has multiple ways for testing the workflow, which seems promising for orchestration and scaling.

1. **Sequential Testing (Single Model at a Time)**

```bash
bash test_models.sh output_dir_name
```

Tests all models in `models.txt` sequentially.

2. **Parallel Testing (Multiple Models)**

```bash
# Basic parallel execution
bash test_models_parallel.sh output_dir_name

# GNU Parallel (recommended for large-scale testing)
bash test_models_parallel_gnu.sh output_dir_name [max_models] [tasks_per_model]

# Examples:
bash test_models_parallel_gnu.sh experiment1        # Default: 5 models, 5 tasks each
bash test_models_parallel_gnu.sh test 3 5           # 3 models, 5 tasks per model
bash test_models_parallel_gnu.sh large_test 10 5    # 10 models, 5 tasks each
```

**GNU Parallel features:**

- Scales to 20-30 models with 200-300 total parallel jobs
- Automatic resource management
- Fast I/O using `/dev/shm` temporary workspace
- Comprehensive error handling and logging

3. **Step-by-Step Testing with Validation**

```bash
# Run all 5 steps with validation
./run_smk_sequential.sh --validate

# Run specific steps
./run_smk_sequential.sh --step2 --step3 --validate --job-id 002

# Run individual steps
./run_smk_sequential.sh --step1 --validate  # Step 1: Summarize ROOT
./run_smk_sequential.sh --step2 --validate  # Step 2: Create NumPy arrays
./run_smk_sequential.sh --step3 --validate  # Step 3: Preprocess
./run_smk_sequential.sh --step4 --validate  # Step 4: Compute scores
./run_smk_sequential.sh --step5 --validate  # Step 5: Categorization

# Custom output directory
./run_smk_sequential.sh --step1 --validate --auto-dir  # Creates timestamped dir
```

## Caveats
It needs Lawrence Berkeley National  Laboratory's CBORG API to access various LLM models, but it should not be very hard to change the Python code and use other APIs.

------
# [DynaMate (protein)](https://github.com/schwallergroup/DynaMate)
DynaMate uses LiteLLM for the GROMACS/AMBER workflow for molecular dynamic (MD) simulation. It checks the pipeline when something goes wrong, allowing the agent to correct course and debug. It also has an interactive agent chat, which might not be interesting for us in terms of workflow orchestration.

It has a single entry Python file
```bash
python main.py --model openrouter/openai/gpt-5-mini
```

## Caveats
It uses a single entry file.

------
# [Agentomics](https://github.com/BioGeMT/agentomics-ml)
Made for biomedical data, Agentomics aims to create new state-of-the-art models for problems in Protein Engineering, Drug Discovery, and Regulatory Genomics.

How it works
1. Input is a CSV training dataset + optional data description
2. Agentomics autonomously experments with various ML models and strategies
3. Output is a trained model ready for inference and a detailed PDF report summarizing the development process and achieved metrics

If using Docker, it has a single entry Bash file
```bash
git clone https://github.com/BioGeMT/agentomics-ml.git
cd agentomics-ml
cp .env.example .env
# Edit .env and set at least one API key (OPENROUTER_API_KEY or OPENAI_API_KEY)

# Download example dataset
./scripts/download_example_dataset.sh

./run.sh
```

## Caveats
It uses a single entry Bash file, and the Bash file contains many `docker` commands (which is not supported on Deception).