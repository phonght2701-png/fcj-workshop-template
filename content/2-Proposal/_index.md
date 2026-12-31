---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## Project V
## Unified AI Orchestrator & Knowledge Vault

### 1. Executive Summary
Project V is a unified AI workspace and Retrieval-Augmented Generation (RAG) platform built for developers, students, and small teams who want multi-provider LLM routing without tab fatigue, vendor lock-in, or unpredictable cloud bills. It combines a React (Vite) "Chat Arena" frontend, a Node.js/Express backend with LangGraph state orchestration, and a PostgreSQL 16 (pgvecto`) Knowledge Vault backed by Amazon S3.

Instead of relying on manual AWS Console setup or exposed SSH keys, the entire stack in ap-southeast-1 (Singapore) is provisioned as code with Terraform. It pairs a hardened t3.micro EC2 host (automatic HTTPS via Caddy) with a private RDS PostgreSQL instance, AWS Systems Manager (SSM) Parameter Store and Session Manager, CloudWatch Logs, and zero-SSH GitHub Actions OIDC deployments. This setup supports a $0.00/month on-demand demo lifecycle (terraform destroy between sessions) and can switch to a public launch (Elastic IP, custom domain, and automated RDS backups) by toggling three Terraform variables.
### 2. Problem Statement
### What’s the Problem?
Modern AI workflows are fragmented across separate web interfaces like Gemini, Groq, and OpenRouter. Rate limits do not align, chat histories stay scattered, and there is no shared document memory across providers. Commercial multi-model SaaS tools lock small teams into recurring per-seat fees, while self-hosted prototypes often suffer from hardcoded .env secrets, publicly exposed databases, open port 22 SSH endpoints, and idle cloud charges that keep running.

### The Solution
Project V brings multi-provider LLM routing and document RAG into a single self-hostable web app deployed on AWS with Terraform:
* **Multi-Provider Routing & Workflows:** Switches across Gemini, Groq, and OpenRouter using priority-based fallback logic (provider_priority), streams responses over SSE (/api/chat/stream), and persists workflow state in PostgreSQL via LangGraph (langgraph_state_table, pending_actions, sessions).
* **Vector Knowledge Vault (RAG):** Stores uploaded raw files in a private, encrypted Amazon S3 bucket and indexes 768/1536-dimension embeddings in PostgreSQL (pgvector, document_memories) for semantic retrieval.
* **Usage Governance & BYOK:** Tracks prompt tokens and latency in telemetry_logs while supporting Bring-Your-Own-Key (BYOK) usage so operators avoid unbounded LLM API bills.
* **Zero-SSH Cloud Operations:** Closes SSH port 22 by default, uses keyless EC2 IAM roles and SSM SecureString secrets, centralizes container logs in CloudWatch, and triggers updates via GitHub Actions OIDC and SSM Run Command.

### Benefits and Return on Investment
Project V removes per-seat SaaS subscription costs for small teams and provides a reusable AWS Infrastructure-as-Code blueprint for AI apps. Because users bring their own free-tier or metered keys (Gemini, Groq, OpenRouter) and the AWS stack spins up in ~5–8 minutes via terraform apply and tears down to $0.00/month via terraform destroy, testing and demo costs stay near zero. Even when left running 24/7 in ap-southeast-1, the full HTTPS-secured RAG stack costs roughly $32.70/month before Free Tier credits—about the same as a single commercial AI Pro subscription.

### 3. Solution Architecture
Project V runs a containerized web stack in ap-southeast-1 (Singapore) with strict network boundaries and no static AWS credentials stored on the host. Public HTTP/HTTPS traffic enters through Caddy on EC2, which automatically provisions Let's Encrypt TLS certificates and proxies requests to the React frontend (project-v-web) and Node.js API (project-v-api). The API connects privately to RDS PostgreSQL (pgvector) inside the VPC via security-group rules and uses its EC2 Instance Profile IAM role to access Amazon S3, SSM Parameter Store, and CloudWatch Logs.

![Project V AWS Solution Architecture](/fcaj-internship-report/images/project-v-architecture.png)
*Figure 1: Project V AWS Solution Architecture in ap-southeast-1 (Singapore) — Terraform-managed, zero-SSH stack with EC2 (Caddy HTTPS), RDS PostgreSQL (pgvector), S3, SSM, CloudWatch Logs, and GitHub Actions OIDC.*


### AWS Services Used
**Amazon EC2 (t3.micro, Ubuntu 24.04 LTS):** Runs Docker Engine and Caddy as an automatic HTTPS reverse proxy, pulling project-v-web and project-v-api from GitHub Container Registry (GHCR). Enforces IMDSv2 and uses a 20 GB encrypted gp3 root volume.
* **Amazon RDS (PostgreSQL 16, db.t4g.micro):** Managed relational and vector database (pgvector) with 20 GB encrypted gp3 storage, publicly_accessible = false, and port 5432 restricted solely to the EC2 security group.
* **Amazon S3 (Standard):** Private Knowledge Vault bucket with BucketOwnerEnforced, AES256 server-side encryption, and all public access blocked for storing uploaded source documents.
* **AWS Systems Manager (Parameter Store, Session Manager, Run Command):** Stores production secrets under /project-v/prod/* as encrypted SecureString parameters, provides audited shell access with port 22 closed, and runs remote zero-SSH deployments.
* **Amazon CloudWatch Logs (/project-v/prod):** Aggregates structured JSON logs from the migrate, api, and web containers via Docker's awslogs driver with a 7-day retention policy to cap storage costs.
* **AWS IAM & OIDC:** Attaches a least-privilege, keyless instance profile (ProjectV-EC2-Role) to EC2 and supports an opt-in GitHub OIDC deploy role so GitHub Secrets never store static AWS keys.
* **Amazon VPC & Elastic IP (Opt-In):** Isolates RDS from the public internet through security-group chaining and provides an optional static aws_eip and custom domain toggle for public launches.

### Component Design 
* **Frontend & Reverse Proxy (project-v-web + Caddy):** Serves the Vite/React Chat Arena SPA behind Caddy, which automates Let's Encrypt TLS certificates and HTTP/3 (QUIC). Defaults to <dashed-ip>.sslip.io in demo mode and switches automatically to custom_domain when configured.
* **Backend API & Agent Orchestrator (project-v-api):** Express.js server handling JWT (HS256) and Google/GitHub OAuth2 authentication, LangGraph state transitions, SSE token streaming, document embedding pipelines, and telemetry_logs quota tracking.
* **Database Migration Runner (project_v_migrate):** Short-lived container that runs versioned SQL migrations (001–004) against RDS on every boot or deployment before the API accepts traffic.
* **Zero-Touch Bootstrap (seed-ssm.ps1 + sync-and-up.sh):** Operators run seed-ssm.ps1 once to push encrypted secrets to SSM Parameter Store. On EC2 boot or rollout, sync-and-up.sh reads those parameters from SSM, writes .env.prod, pulls pre-built GHCR images, and launches the stack using docker-compose.release.yml overlaid with docker-compose.aws.yml.
* **CI/CD Pipeline (GitHub Actions + GHCR):** Builds and pushes versioned container images to GHCR on release tags. When enabled, deploy-aws.yml assumes the GitHub OIDC role and triggers /opt/project-v/sync-and-up.sh on EC2 via SSM Run Command.

### 4. Technical Implementation
**Implementation Phases**

1. **Phase 1 — Foundation & Local Development:** Created PostgreSQL schemas and migrations 001`–`004, implemented JWT and Google/GitHub OAuth2 authentication in Express, built the React Chat Arena UI, and containerized local development with Docker Compose.
2. **Phase 2 — Multi-Provider AI & Knowledge Vault:** Added priority-based routing across Gemini, Groq, and OpenRouter, integrated LangGraph state persistence and SSE streaming, built the S3 + pgvector document ingestion pipeline, and added telemetry_logs quota controls.
3. **Phase 3 — Release Packaging & AWS IaC:** Published project-v-api and project-v-web images to GHCR, authored Terraform templates in infra/, created seed-ssm.ps1 (to populate SSM Parameter Store) and sync-and-up.sh (to fetch secrets and start containers on EC2), added docker-compose.aws.yml as an override for CloudWatch Logs, and created the deploy-aws.yml GitHub Actions OIDC workflow.
4. **Phase 4 — Live Rehearsal, Hardening & Launch Toggles:** Provisioned the stack end-to-end in ap-southeast-1, resolved Terraform kms_key_arn null-handling and Docker Engine awslogs-stream driver issues, verified automatic HTTPS and CloudWatch log ingestion, added opt-in enable_elastic_ip, custom_domain, and production_mode toggles, and verified clean $0.00 teardown.


**Technical Requirements**
- Apps and run time: Node.js/Express back end, React/Vite front end, PostgreSQL 16 with pgvector added, Caddy version 2 as reverse proxy, Docker Engine and Compose version 2 to build and run containers, and GitHub Container Registry to store them.

- To provision and configure the environment in AWS, Terraform version 1.17 or greater were used with the aws provider version 5.100 or so, along with various scripts written in PowerShell and Bash to be run from GitHub Actions using OIDC to assume the necessary IAM roles.

- From a security standpoint, SSH access to EC2 instances is not allowed. Instance metadata service version 2 must be used. IAM policies created to allow access to resources in this project are limited to those with an ARN beginning with project-v/prod. Secrets are encrypted using a key created and store locally to encrypt the value before storing it in SSM Parameter Store as type SecureString. Changes to infrastructure are made in one set of repositories, and to the applications in another, to avoid conflicts when merging features into main.

### 5. Timeline & Milestones
**Project Timeline**
- Phase 1, Core App & Auth (Weeks 1–2 (Early Nov 2026)): Database migrations (001–004), JWT + Google/GitHub OAuth2, React Chat Arena UI, local Docker Compose stack.

- Phase 2, AI Routing & RAG (Weeks 3–4 (Late Nov 2026)): Multi-provider routing (Gemini/Groq/OpenRouter), LangGraph state table, SSE streaming, pgvector Knowledge Vault, telemetry logging.

- Phase 3, Release & AWS IaC (Weeks 5–6 (Early Dec 2026)): GHCR v1.0.0 release packaging, Terraform IaC (infra/), SSM Parameter Store boot, CloudWatch Logs override, GitHub Actions OIDC workflow.

- Phase 4, Verification & Handoff (Weeks 7–8 (Late Dec 2026)): Live ap-southeast-1 rehearsal & bugfixes, HTTPS + CloudWatch verification, opt-in Elastic IP / custom domain / RDS production_mode toggles, clean $0.00 teardown, and final workshop/report documentation.

### 6. Budget Estimation
You can view the live estimate on the [AWS Pricing Calculator] https://calculator.aws/#/estimate?id=8c2e71734d5147827573f926fa9d6f0b9d536047, 

or open the 
[Budget Estimation File (PDF)](/fcaj-internship-report/images/project-v-budget.pdf).

### Infrastructure Costs
- **AWS Services (ap-southeast-1 — Singapore, 24/7 On-Demand before Free Tier credits):**    
    - Amazon EC2: ≈$11.56/month (1× Linux instance running 730 hrs/month, Docker Engine, Caddy reverse proxy).
    - Amazon VPC: ≈$3.65/month (1× in-use public IPv4 address at $0.005/hr).
    - Amazon RDS for PostgreSQL 16: ≈$21.01/month (~$18.25 compute + ~$2.76 encrypted storage).
    - Amazon S3 (Standard): ≈$0.13/month (~5 GB Knowledge Vault objects and ~2,000 requests).
    - Amazon CloudWatch Logs: ≈$0.00/month (7-day retention, within the 5 GB/month Free Tier allowance).
    - AWS Systems Manager: $0.00/month (Standard SecureString parameters; EC2 management carries no added Systems Manager fee).
    - AWS IAM & GitHub OIDC: $0.00/month (keyless EC2 instance profile and federated deployment role).
    - Data Transfer Out: ≈$0.00/month (under 100 GB/month Free Tier egress allowance).

**Total (24/7 Live Mode):** ≈$36.35/month (~$436.20/12 months).** 

**Total (Demo-Off Mode):** $0.00/month ($0.00/12 months).**

**Hardware & Software Licensing:** $0.00 one-time.

**LLM API Usage:** $0.00 fixed operator spend under Bring-Your-Own-Key.

### 7. Risk Assessment
#### Risk Matrix
- **LLM Provider Outages or Rate Limits:** High impact, medium probability.
- **Credential Exposure or Unauthorized Server Access:** High impact, low probability.
- **Idle AWS Cost Overruns or Forgotten Resources:** Medium impact, medium probability.
- **Single-Node Downtime (t3.micro / Single-AZ RDS):** Medium impact, low-to-medium probability.
- **Accidental Database Destruction or Schema Migration Failure:** High impact, low probability.

#### Mitigation Strategies
- **LLM Providers:** Priority-based fallback routing (provider_priority) across Gemini, Groq, and OpenRouter, paired with telemetry_logs token and quota tracking to throttle runaway requests.
- **Security & Access:** SSH port 22 closed by default, IMDSv2 enforced on EC2, private RDS isolated via security-group chaining, least-privilege IAM role (ProjectV-EC2-Role), secrets stored as SSM SecureString parameters (with LOCAL_KMS_KEY wrapping user BYOK keys in PostgreSQL), and GitHub Actions OIDC instead of static AWS keys.
- **Cost Control:** 7-day CloudWatch log retention, AWS Budgets billing alerts, and Terraform-managed lifecycle teardowns between demo sessions.
- **Availability & Sizing:** Pre-built GHCR images keep on-host RAM usage predictable on t3.micro, and stateless containers keep durable data decoupled in RDS and S3.
- **Data Safety:** Opt-in production_mode Terraform toggle enabling 7-day automated RDS backups, final snapshots (project-v-db-final-snapshot), and deletion_protection = true once real user data is stored.

#### Contingency Plans
- **If an LLM provider fails or hits quota:** Fail over to the next configured provider in provider_priority or prompt the user to switch/update their BYOK key.
- **If a deployment breaks or containers fail to start:** Roll back to a previously tagged GHCR image (e.g., v1.0.0) via GitHub Actions deploy-aws.yml or re-run /opt/project-v/sync-and-up.sh over SSM Session Manager.
- **If AWS experiences an outage or demo budget runs low:** Run the identical containerized stack locally via docker-compose.release.yml (--profile local-db) with zero AWS dependencies, or run terraform destroy to stop hourly EC2, RDS, and IPv4 billing while keeping /project-v/prod/* SSM parameters intact.
- **If credentials are suspected compromised:** Rotate values with seed-ssm.ps1 and re-execute sync-and-up.sh via SSM Run Command to refresh .env.prod and restart containers.
- **If RDS data is corrupted or accidentally dropped (in production_mode):** Restore PostgreSQL from automated RDS snapshots or the final snapshot.

### 8. Expected Outcomes
#### Technical Improvements: 
- **Unified AI & RAG Workflow:** Replaces scattered single-provider chat tabs with one workspace offering priority-based multi-LLM routing, streaming responses, LangGraph workflow state, and `gvector document retrieval backed by private S3 storage.
- **Reproducible Zero-SSH Operations:** Replaces manual AWS Console configuration with Terraform IaC (infra/), allowing the full HTTPS stack (EC2, Caddy, RDS, S3, SSM, CloudWatch) to spin up consistently in ~5–8 minutes and tear down cleanly when idle.
- **Observable & Hardened Deployment:** Streams structured container logs to CloudWatch (/project-v/prod) without SSH exposure, static GitHub AWS keys, or publicly reachable database ports.
- **Flexible Compute & Launch Path:** Supports easy vertical scaling by adjusting ec2_instance_type (e.g., from t3.micro to t3.small/t3.medium) and transitions from sslip.io demos to custom domains via three opt-in Terraform flags (enable_elastic_ip, custom_domain, production_mode).

#### Long-term Value
- **Reusable Cloud + AI Reference Architecture:** Provides a documented blueprint combining self-hostable Docker packaging (docker-compose.release.yml) with production-minded AWS IaC for future team or portfolio projects.
- **Conflict-Free Team Scalability:** Keeping infra/ decoupled from client/ and server/ lets feature developers ship new models, UI views, and RAG enhancements on separate branches without breaking deployment pipelines.
- **Practical Cost-to-Capability Baseline:** Demonstrates how small student or startup teams can run an HTTPS-secured, multi-provider RAG platform for $0.00/month while idle or roughly $36/month 24/7 (before credits), avoiding heavy SaaS seat fees while leaving room to add Multi-AZ failover or CDN layers if user traffic grows.