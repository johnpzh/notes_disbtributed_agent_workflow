# GenoMAS
1. Has multiple agents.
2. Possibly contains data-intensive tasks; the input data is about 42 GB, but not sure if IO-bound data transfer happens in the middle of the workflow.
3. Possibly contains inference-intensive calls to LLMs; about 3000 messages between agents for 20 problems, but not sure the relationship between a message and a call to LLMs.
4. Contains compute-intensive tasks; there is data preprocessing stage and an agent assigned for that.
5. Conclusion: strong candidate.
# SRAgent / scBaseCount
1. Has a supervisor agent and a bunch of sub-agents.
2. Possibly contains data-intensive tasks; download SRA datasets, retrieve key metadata, and store annotations in database (PostgreSQL).
3. Possibly contains inference-intensive calls to both trained model and LLMs; 
	1. they trained a State Embedding Model (SE-600M) to embed the Tabula Sapiens and Human Brain atlas data; they trained a logistic regression model to classify cell type based on the SE-600M embeddings.
	2. SRAgent has processed 208,939 datasets, estimated token usage of $13.2\times10^{12}$ at a cost of $17,000.
4. Contains compute-intensive tasks; use STARsolo tool for data processing, generating 15 count matrices per dataset.
5. Conclusion: strong candidate.
# SciLink
1. Has multiple agents. It is a agentic framework.
2. Possibly contains data-intensive tasks; SciLink itself is a framework that supports diverse workflows. The example workflows can contain data-intensive tasks.
3. Possibly contains inference-intensive calls to both trained model and LLMs;
	1. For Example 1, the agent can use deep convolutional neural networks and a Gaussian mixture model for identification.
	2. StructureGenerator agent generates Python scripts.
4. Contains compute-intensive tasks; Contains DFT (Density Functional Theory) calculations.
5. Conclusion: strong candidate for some example workflows.
# AI Scientist-v2
1. Has multiple agents. It is an agentic framework.
