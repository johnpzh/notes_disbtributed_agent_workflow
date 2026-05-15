
# Papers

## Serverless Supercomputing: High Performance Function as a Service for Science, R. Chard, arXiv 2019

- Paper: https://arxiv.org/abs/1908.04907
- Code: https://github.com/globus/globus-compute

These new methods require new approaches for scientific computing in which computation is mobile, so that, for example, it can occur near data, be triggered by events (e.g., arrival of new data), or be offloaded to specialized accelerators. They also require new design approaches in which **monolithic applications can be decomposed into smaller components**, that may in turn be executed separately and **on the most efficient resources**. To address these needs we propose **funcX**---a high-performance function-as-a-service (FaaS) **platform** that enables intuitive, flexible, efficient, scalable, and performant remote function execution on existing infrastructure including clouds, clusters, and supercomputers. It allows users to register and then execute Python functions without regard for the physical resource location, scheduler architecture, or virtualization technology on which the function is executed---an approach we refer to as "serverless supercomputing."

A follow-up work: **funcX: Federated Function as a Service for Science, Z. Li, arXiv 2022**
- Paper: https://arxiv.org/abs/2209.11631

## Cloud Programming Simplified: A Berkeley View on Serverless Computing, E. Jonas, UC Berkeley Technical Report, 2019

- Paper: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-3.html
- Code: N/A

This paper gives a quick **history of cloud computing**, including an accounting of the predictions of the 2009 Berkeley View of Cloud Computing paper, explains the **motivation for serverless computing**, describes applications that stretch the current limits of serverless, and then lists obstacles and research opportunities required for serverless computing to fulfill its full potential. Just as the 2009 paper identified challenges for the cloud and predicted they would be addressed and that cloud use would accelerate, we **predict** these issues are solvable and that serverless computing will grow to dominate the future of cloud computing.

## High-Performance Serverless Computing: A Systematic Literature Review on Serverless for HPC, AI, and Big Data, V. Besozzi, arXiv 2026

- Paper: https://arxiv.org/abs/2601.09334
- Code: N/A

This paper presents a comprehensive systematic literature review of **122 research articles** published between **2018 and early 2025**, exploring the use of the **serverless paradigm** to develop, deploy, and orchestrate compute-intensive applications across cloud, high-performance computing, and hybrid environments. From these, a taxonomy comprising eight primary research directions and nine targeted use case domains is proposed, alongside an analysis of recent publication trends and collaboration networks among authors, highlighting the growing interest and interconnections within this emerging research field.

-------
# Books

## Serverless Architectures on AWS, 2nd ed. by Yan Cui, Ajay Nair, Peter Sbarski

-------
# How to Run Serverless?

Think of AWS Batch as a cloud job queue plus autoscaling worker pool.

**AWS Batch Pieces**

- **Compute environment:** where jobs run, such as EC2, Spot, Fargate, or EKS.
- **Job queue:** where submitted jobs wait.
- **Job definition:** reusable recipe: container image, command, vCPU, memory, IAM role, retries.
- **Job:** one actual run of that recipe.

A simple mental model:

```
You submit 500 jobs
        |
AWS Batch job queue
        |
AWS Batch scheduler
        |
EC2 / Spot / Fargate workers automatically created
        |
Each container processes one input shard/sample/file
        |
Outputs go to S3
```

**Example: Run 500 Genomics Samples**  

Suppose you have 500 samples listed in:

```plain
s3://my-genomics-bucket/manifests/samples.txt
```

Each line is one sample ID or input file. You build a Docker image containing your toolchain:

```plain
123456789012.dkr.ecr.us-west-2.amazonaws.com/genomics-tools:latest
```

Inside the container, your script reads the AWS Batch array index:

```python
# /app/run_sample.py
import os

idx = int(os.environ["AWS_BATCH_JOB_ARRAY_INDEX"])
print(f"Processing sample index {idx}")

# In a real job:
# 1. Download sample metadata/input from S3
# 2. Run bwa/samtools/gatk/etc.
# 3. Upload result to S3

```

Then your AWS Batch job definition says: “run this container with 4 vCPUs and 16 GB memory.”

Abbreviated example:

```bash
aws batch register-job-definition \
  --job-definition-name genomics-align \
  --type container \
  --container-properties '{
    "image": "123456789012.dkr.ecr.us-west-2.amazonaws.com/genomics-tools:latest",
    "command": ["python", "/app/run_sample.py"],
    "resourceRequirements": [
      {"type": "VCPU", "value": "4"},
      {"type": "MEMORY", "value": "16384"}
    ],
    "jobRoleArn": "arn:aws:iam::123456789012:role/BatchJobS3AccessRole"
  }'
```

Then submit 500 parallel child jobs with one command:

```bash
aws batch submit-job \
  --job-name align-1000g \
  --job-queue genomics-queue \
  --job-definition genomics-align \
  --array-properties size=500
```

**With Nextflow**  

For scientific workflows, you usually do not call aws batch submit-job yourself for every task. Nextflow does that for you.

Example `nextflow.config`:

```groovy
process.executor = 'awsbatch'
process.queue = 'genomics-queue'
workDir = 's3://my-genomics-bucket/nextflow-work'
aws.region = 'us-west-2'

process {
  container = '123456789012.dkr.ecr.us-west-2.amazonaws.com/genomics-tools:latest'
}
```

Then a process might say:

```groovy
process ALIGN {
  cpus 4
  memory '16 GB'

  input:
  path reads

  output:
  path '*.bam'

  script:
  """
  bwa mem ref.fa $reads | samtools sort -o sample.bam
  """
}
```

You run:

```bash
nextflow run main.nf -profile aws
```

## Notes

1. The container (Docker) image is basically required. AWS Batch runs jobs as **containerized workloads**, and the Nextflow AWS Batch executor requires each process to specify a Docker/container image. The image must be reachable by AWS Batch, for example from ECR, Docker Hub, or Quay.
2. Nextflow finds AWS credentials in the normal AWS ways: Nextflow config keys, `~/.aws/credentials`, `~/.aws/config`, `AWS_PROFILE`, `AWS_ACCESS_KEY_ID`, default profile, or SSO credentials.
3. The full flow is:
```plain
You run Nextflow locally or on an EC2 launcher
        |
Nextflow reads -profile aws
        |
Uses AWS credentials/profile/role
        |
Calls AWS Batch in aws.region
        |
Submits each process to process.queue
        |
AWS Batch starts containers on EC2/Spot/Fargate
        |
Intermediate files go to S3 workDir
        |
AWS bills the AWS account tied to those credentials
```
4. For `--array-properties size=500`, it does not mean 500 VMs, but only 500 **containers**. Multiple contains might be packed onto the same instance.
5. The 500 jobs can use the array index, parameters, or a manifest file to process **different input**, even though they run the same job definition.
6. For serious HPC-style communication, especially low-latency MPI, consider **AWS ParallelCluster with Slurm**. That is closer to traditional HPC: submit a job asking for N nodes, and Slurm/cloud autoscaling provisions the compute.

| Scenario                  | AWS approach                                       |
| ------------------------- | -------------------------------------------------- |
| Many independent jobs?    | **AWS Batch** array jobs or Nextflow on AWS Batch. |
| Workflow DAG?             | Nextflow / Pegasus / Snakemake on AWS Batch.       |
| One job needs many nodes? | AWS Batch multi-node parallel job.                 |
| Real HPC/MPI environment? | **AWS ParallelCluster** + Slurm.                   |
