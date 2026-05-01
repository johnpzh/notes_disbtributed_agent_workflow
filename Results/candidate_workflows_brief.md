# GenoMAS
GenoMAS is a multi-agent LLM framework for end-to-end automated **gene expression** analysis.
1. Has multiple **agents**.
2. Possibly contains **data-intensive** tasks; the input data is about 42 GB, but not sure if IO-bound data transfer happens in the middle of the workflow.
3. Possibly contains **inference-intensive** calls to LLMs; about 3000 messages between agents for 20 problems, but not sure the relationship between a message and a call to LLMs.
4. Contains **compute-intensive** tasks; there is data preprocessing stage and an agent assigned for that.
5. Conclusion: **strong candidate**.
# SRAgent / scBaseCount
SRAgent / scBaseCount is a continuously running, AI-agent-curated pipeline that **mines** all publicly accessible 10x Genomics single-cell RNA-seq datasets from NCBI's Sequence Read Archive (**SRA**), curates their metadata, and uniformly **reprocesses** raw reads into harmonized count matrices.
1. Has a supervisor agent and a bunch of **sub-agents**.
2. Possibly contains **data-intensive** tasks; download SRA datasets, retrieve key metadata, and store annotations in database (PostgreSQL).
3. Possibly contains **inference-intensive** calls to both trained model and LLMs; 
	1. they trained a State Embedding Model (SE-600M) to embed the Tabula Sapiens and Human Brain atlas data; they trained a logistic regression model to classify cell type based on the SE-600M embeddings.
	2. SRAgent has processed 208,939 datasets, estimated token usage of $13.2\times10^{12}$ at a cost of $17,000.
4. Contains **compute-intensive** tasks; use STARsolo tool for data processing, generating 15 count matrices per dataset.
5. Conclusion: **strong candidate**.
# SciLink
SciLink is an multi-agent AI framework for **materials characterization** that "operationalizes serendipity" by automatically **converting** raw experimental observations (microscopy images, hyperspectral datacubes, 1D spectra) into structured falsifiable scientific claims, **scoring** those claims for novelty against the published literature, and triggering theory-in-the-loop **simulations** (currently DFT via VASP) for any flagged-novel finding
1. Has multiple **agents**. It is a agentic framework.
2. Possibly contains **data-intensive** tasks; SciLink itself is a framework that supports diverse workflows. The example workflows can contain data-intensive tasks.
3. Possibly contains **inference-intensive** calls to both trained model and LLMs;
	1. For Example 1, the agent can use deep convolutional neural networks and a Gaussian mixture model for identification.
	2. StructureGenerator agent generates Python scripts.
4. Contains **compute-intensive** tasks; Contains DFT (Density Functional Theory) calculations.
5. Conclusion: **strong candidate** for some example workflows (3 examples in the paper).
# AI Scientist-v2
AI Scientist v2 is an agentic system that runs the full ML-research lifecycle: an experiment-manager agent expands a best-first agentic tree search over candidate research directions; each node spawns LLM-written code that trains and evaluates ML models on real datasets; results are inspected by a vision-language critique agent; surviving branches eventually feed manuscript and review agents
1. Has multiple agents. It is an agentic framework.
